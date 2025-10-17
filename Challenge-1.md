function Get-IOCFromWebPage {
    param(
        [string]$Url = "http://10.0.17.47/IOC.html"
    )
    
    try {
        # Fetch the web page content
        $response = Invoke-WebRequest -Uri $Url -UseBasicParsing
        $content = $response.Content
        
        # Extract table rows using regex to match <td> tags
        $iocList = @()
        
        # Match pairs of <td> elements (Pattern and Explanation)
        $pattern = '<td>([^<]+)</td>\s*<td>([^<]+)</td>'
        $matches = [regex]::Matches($content, $pattern)
        
        foreach ($match in $matches) {
            $iocPattern = $match.Groups[1].Value.Trim()
            $explanation = $match.Groups[2].Value.Trim()
            
            # Skip header row
            if ($iocPattern -ne 'Pattern' -and $iocPattern -ne '') {
                $iocList += [PSCustomObject]@{
                    Pattern = $iocPattern
                    Explanation = $explanation
                }
            }
        }
        
        return $iocList
    }
    catch {
        Write-Error "Failed to retrieve IOC data: $_"
        return $null
    }
}

# Example usage:
$iocs = Get-IOCFromWebPage
$iocs | Format-Table -AutoSize