Used to reduce the horizontal space of code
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