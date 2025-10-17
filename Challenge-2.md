function Get-ApacheAccessLogs {
    param(
        [string]$LogPath
    )
    
    $logs = Get-Content -Path $LogPath | ForEach-Object {
        $parts = $_ -split ' '
        
        [PSCustomObject]@{
            IP = $parts[0]
            Time = $parts[3].TrimStart('[')
            Method = $parts[5].TrimStart('"')
            Page = $parts[6]
            Protocol = $parts[7].TrimEnd('"')
            Response = $parts[8]
            Referrer = $parts[10].Trim('"')
        }
    }
    
    return $logs
}

# Usage:
$logs = Get-ApacheAccessLogs -LogPath "path to access log"
$logs | Format-Table -AutoSize