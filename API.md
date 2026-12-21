# Prism Local API — Developer Guide

### Prism Local API v1 (opt-in)

Enable **09 - Prism Local API** in Windhawk. Works without Prism Bridge or a Debrid account.
This is a read-only local named pipe, not an official IDM API.

- Pipe: `\\.\pipe\IDM-Prism.API.v1.<Windows session ID>`
- Connect using read/write access, read one UTF-8 newline-terminated JSON object, then close.
  No request body needed. Optional one-byte ACK after reading. Reconnect to refresh.
- One client at a time; retry on busy. Recommended polling interval: 2 seconds.
- Only the current Windows account is granted access; remote clients are rejected.
- Scope is the current native list/category plus recent observed logs, not a global download database.
  Select **All Downloads** for broader coverage. Unknown fields are null; an unavailable
  report has `available:false` (do not interpret this as zero active downloads).
- `partial:true` means the native list coverage is limited. Counters describe
  observed rows, not the entire IDM database; `truncated:true` means only the first 128 prioritized results are returned.
  Active/queued/incomplete rows take priority over history. No private URLs or destination
  paths are exported. The API does not initiate downloads or expose credentials.
- `progress` is numeric 0–100 or null; speed, size and ETA are native localized strings
  or null, not estimated byte counts. `status` is downloading, queued, paused, incomplete,
  failed, cancelled, completed, stopped, resuming or unknown. Row order and filenames are not stable IDs.

PowerShell example (Windows PowerShell / PowerShell 7):

```powershell
$id = (Get-Process -Id $PID).SessionId
$pipe = [IO.Pipes.NamedPipeClientStream]::new('.', "IDM-Prism.API.v1.$id", [IO.Pipes.PipeDirection]::InOut)
try {
    $pipe.Connect(2000)
    $reader = [IO.StreamReader]::new($pipe, [Text.Encoding]::UTF8)
    try {
        $line = $reader.ReadLineAsync()
        if (-not $line.Wait(5000)) { throw 'Prism API response timeout' }
        if ($null -eq $line.Result) { throw 'Prism API disconnected' }
        $line.Result | ConvertFrom-Json
    } finally { $reader.Dispose() }
} finally { $pipe.Dispose() }
```

### Download tracking and API extensions

- Supports single and double DwnlData layouts and optional configured temporary roots. Transfers are tracked by log path and numeric transfer ID, not URL alone.
- `download_id`, `downloaded_bytes`, `total_bytes`, `speed_bytes_per_sec`, `resumeSupported`, `resumeAvailable`, `partialDataPresent`: observed transfer metrics and resume evidence; null means unknown.
- `resumeCount`, `sessionCount`, `lastResumeAt`, `lastActivityAt`, `remainingBytes`, `activeConnections`, `isResuming`, `statusSource`: observed session metrics. Times are nullable Unix seconds; connection counts are observed, not configured limits. Sources: native, log, combined, native_action or native_progress.
- Explicit resume markers and verified recent increases in timestamped downloaded bytes invalidate stale stop intent; a recent increase can override a stale native paused/incomplete status. Equal bytes with nonzero speed are not resume evidence. Explicit newer stop actions and completion remain authoritative. Log-only Cancel by user means stopped unless native evidence distinguishes Pause or Cancel.
- Nullable lastTransferAt (Unix seconds) records the last verified byte increase in the current log phase; it is cleared on logged stop, completion or a new resume phase. No API version or pipe-name change.
- Native progress fallback compares consecutive complete scans of the same IDM report, matching unique URL or unique name and size. A recent percentage increase can establish downloading without a log or rate column; unchanged progress alone cannot establish pause. No fabricated byte or speed metrics.
- Resume availability is based on range support and retained local parts, not a guarantee of future server acceptance. Counters reflect observed logs, not lifetime history.
- Bridge and API share evidence. Native scans and log coverage may be filtered or incomplete; duplicate suppression requires verified entries or recent launches. Unconfirmed requests can be retried after 15 seconds. Weak name/size matches are display-only.
