This script monitors CPU and memory usage, then saves the results to a log file.

Steps

Run PowerShell as Administrator.

Execute the script to start monitoring.

PowerShell Script
# Define log file location
$LogFile = "C:\Logs\SystemPerformance.log"

# Monitor system performance
$CPU = Get-Counter '\Processor(_Total)\% Processor Time'
$Memory = Get-Counter '\Memory\Available MBytes'

# Save to log file
$LogEntry = "$(Get-Date) - CPU Usage: $($CPU.Readings)%, Available Memory: $($Memory.Readings)MB"
Add-Content -Path $LogFile -Value $LogEntry

Write-Output "System performance logged to $LogFile"



