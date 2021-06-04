```PowerShell
$comps = Get-ADComputer -Filter { Name -like "gelib-4c-*" }
foreach($comp in $comps.Name) {
    Write-Host "Processing $comp..."
    Invoke-Command -ComputerName $comp -ScriptBlock {
        # Do stuff here
    }    
}
```

TO DO: Add Examples