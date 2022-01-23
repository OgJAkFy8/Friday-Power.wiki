Splatting makes your commands shorter and easier to read. Plus you can reuse the splatting values in different commands.

As defined by Microsoft: Splatting is a method of passing a collection of parameter values to a command as a unit.  
```PowerShell
Test-NetConnection -ComputerName github.com -TraceRoute -InformationLevel Detailed -ErrorAction Stop
```

Uses a hash table to feed the parameters to the cmdlet
```PowerShell
$Splat = @{
  ComputerName     = 'github.com'
  TraceRoute       = $true
  InformationLevel = 'Detailed'
  ErrorAction      = 'Stop'
}

Test-NetConnection @Splat
```
A reuse command might be
```PowerShell
$Failed = @{ForegroundColor = White ;BackgroundColor = Red}
$Passed = @{ForegroundColor = White ;BackgroundColor = Green}

if(Test-Connection localhost -Quiet){Write-host 'Good address' @Passed}
if(Test-Connection localhost -Quiet){Write-host 'Bad address' @Failed}
```
Remember this is about making the code more readable with shorter lines.

You can take this whole thing one step farther
```PowerShell
$Splat = @{
  ComputerName = 'github.com'
  TraceRoute       = $true
  InformationLevel = 'Detailed'
  ErrorAction      = 'Stop'
}
$Splat.ComputerName = Read-Host 'Computer Name'

Test-NetConnection @Splat
```