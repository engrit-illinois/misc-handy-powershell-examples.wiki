# Code
```PowerShell
# Edit this according to the computer name you'd like to match against
$computerName = "engr-comp-*"

$comps = Get-ADComputer -Filter { Name -like $computerName }
foreach($comp in $comps.Name) {
    Write-Host "Processing $comp..."
    Invoke-Command -ComputerName $comp -ScriptBlock {
        # Do stuff here
    }    
}
```
# Description
This block of code will allow you to run some other block of code on multiple remote computers via the [Invoke-Command](https://docs.microsoft.com/en-us/powershell/module/microsoft.powershell.core/invoke-command?view=powershell-7.1) cmdlet, which will run your script block as if it were run locally on each of the remote computers.

# Examples

## Example 1: Create a folder at `C:\temp` on all computers starting with `ae-`

```PowerShell
$computerName = "ae-*"

$comps = Get-ADComputer -Filter { Name -like $computerName }
foreach($comp in $comps.Name) {
    Write-Host "Processing $comp..."
    Invoke-Command -ComputerName $comp -ScriptBlock {
        if(-not (Test-Path C:\temp)) {
            New-Item -ItemType "directory" -Path "C:\temp"
        }
    }    
}
```

## To Do:
* Add a useful example or two