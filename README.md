# Defender Scan Schedule Deployment

PowerShell scripts that configure Microsoft Defender Antivirus scan schedules, signature updates and scan behaviour on Windows servers in Azure. Deployment uses Azure Run Command, so the servers need no RDP, WinRM or inbound access.

| Script | Runs on | Purpose |
|---|---|---|
| `Set-DefenderScanSchedule.ps1` | Each target server | Applies the Defender settings and reports what is in effect |
| `Invoke-DefenderScanScheduleDeployment.ps1` | Your admin machine | Finds Windows servers in a subscription and runs the script on each one in parallel |

## Features

- Targets every running Windows VM in a subscription, or only the resource groups you choose
- Optional support for Azure Arc-enabled Windows servers
- Skips workstation OS (for example AVD session hosts) automatically
- Runs servers in parallel, with a configurable throttle limit
- Dry-run mode (`-WhatIf`) lists the targets without changing anything
- Writes a per-server result CSV and summarises anything that needs review
- Flags policy overrides (GPO, Intune or MDE security settings management) where the scan type, day or time in effect doesn't match what was requested

## Requirements

- PowerShell 7 or later (the wrapper uses `ForEach-Object -Parallel`)
- Az PowerShell modules: `Az.Accounts`, `Az.Compute`, plus `Az.ConnectedMachine` for `-IncludeArc`
- RBAC:
  - Azure VMs: **Virtual Machine Contributor**, or a custom role with `Microsoft.Compute/virtualMachines/runCommand/action`
  - Arc servers: **Azure Connected Machine Resource Administrator**
- Target servers:
  - VM agent in a Ready state
  - Outbound HTTPS (443) to Azure (the `AzureCloud` service tag), or Run Command results won't return
  - Microsoft Defender Antivirus installed and running
  - Arc agent 1.33 or later for Arc run command

```powershell
Install-Module Az.Accounts, Az.Compute -Scope CurrentUser
Install-Module Az.ConnectedMachine -Scope CurrentUser   # only for -IncludeArc
```

## Quick start

Keep both scripts in the same folder.

```powershell
Connect-AzAccount

# Dry run: list targets only
.\Invoke-DefenderScanScheduleDeployment.ps1 -SubscriptionId <subscription-id> -WhatIf

# Deploy with defaults (Full scan, Sunday 02:00)
.\Invoke-DefenderScanScheduleDeployment.ps1 -SubscriptionId <subscription-id>

# Deploy to specific resource groups with a custom schedule
.\Invoke-DefenderScanScheduleDeployment.ps1 -SubscriptionId <subscription-id> `
    -ResourceGroupName rg-app,rg-sql -ScanDay Saturday -ScanTime 00:00

# Exclude servers and include Arc machines
.\Invoke-DefenderScanScheduleDeployment.ps1 -SubscriptionId <subscription-id> `
    -ExcludeVmName vm-legacy01 -IncludeArc -CpuLoadFactor 30
```

## Parameters

### Targeting (wrapper only)

| Parameter | Default | Description |
|---|---|---|
| `-SubscriptionId` | *required* | Target subscription |
| `-ResourceGroupName` | all | One or more resource groups to limit the run to |
| `-ExcludeVmName` | none | Server names to skip |
| `-IncludeArc` | off | Also target connected Arc-enabled Windows servers |
| `-ThrottleLimit` | 10 | Maximum servers processed in parallel (1 to 50) |
| `-ScriptPath` | same folder | Path to `Set-DefenderScanSchedule.ps1` |
| `-OutputCsv` | current folder | Results file path |
| `-WhatIf` | off | List targets without running anything |

### Defender settings

| Parameter | Default | Description |
|---|---|---|
| `-ScanType` | `Full` | `Quick` or `Full` for the scheduled scan |
| `-ScanDay` | `Sunday` | `Everyday`, a day of the week, or `Never` |
| `-ScanTime` | `02:00` | Scheduled scan start time (24h, `HH:mm`) |
| `-DailyQuickScanTime` | empty | Optional daily quick scan time. Empty disables it |
| `-SignatureUpdateIntervalHours` | `4` | Hours between signature update checks (0 to 24, 0 disables) |
| `-CpuLoadFactor` | `50` | Maximum average CPU % a scan can use (5 to 100) |
| `-CheckSignaturesBeforeScan` | `$true` | Update signatures before a scheduled scan |
| `-ScanOnlyIfIdle` | `$false` | Only run scheduled scans when the server is idle |
| `-EnableCatchupScans` | `$false` | Run a missed scheduled scan later |
| `-RandomiseScheduleTimes` | `$false` | Randomise scan start times within a window |

## Output

The console shows each server's result as it completes, then a summary by status. Full details go to `DefenderScanSchedule_<timestamp>.csv`.

| Status | Meaning |
|---|---|
| `Success` | Settings applied and verified |
| `SuccessWithWarnings` | Applied, but something needs a look (for example a policy override or Defender in passive mode) |
| `Skipped` | Workstation OS, no changes made |
| `Failed` | The script ran but could not apply the settings |
| `Error` | Run Command failed (agent not ready, permissions, connectivity) |
| `NotRunning` | VM was stopped or deallocated and was not touched |
| `Unknown` | No recognisable output returned |

## Verifying on a server

```powershell
Get-MpPreference | Format-List ScanParameters, ScanScheduleDay, ScanScheduleTime, `
    DisableCatchupFullScan, DisableCatchupQuickScan, RandomizeScheduleTaskTimes, SignatureUpdateInterval
```

| Value | Meaning |
|---|---|
| `ScanParameters` | 1 = Quick, 2 = Full |
| `ScanScheduleDay` | 0 = Everyday, 1 = Sunday ... 7 = Saturday, 8 = Never |
| `DisableCatchupFullScan : True` | Catch-up is **off** (Defender stores the negative) |

## Notes and limitations

- **Policy wins.** Settings from Group Policy, Intune or MDE security settings management take precedence over `Set-MpPreference`. Change those at the source.
- **Partial verification.** The drift check compares scan type, day and time only. Other settings are reported but not compared.
- **Run Command limits.** Scripts run as SYSTEM, output is limited to the last 4,096 bytes, and only one Run Command can run on a VM at a time.
- **Catch-up off.** With the default `-EnableCatchupScans $false`, a server that is off at the scheduled time skips that week's scan.
- **Randomisation off.** With the default `-RandomiseScheduleTimes $false`, every server starts scanning at the same time. On shared storage, consider staggering by resource group.
- **Arc run commands** are created as resources and removed after each run.

## Disclaimer

Provided as is, with no warranty. Test with `-WhatIf` and then a single non-production resource group before wider rollout.
