Using the following
* Trim
* TrimStart
* TrimEnd
* Replace

### Example List 
```PowerShell
$computerNames = 'WCSTRAA01
  ___WCSTRAA02
  WCSTRAA03
  ___WCSTRAA04
  WCSTRAA05
  ___WCSTRAA06
  WCSTRAA07
  ___WCSTRAA08
  000WCSTRAA09
  ___0000NEDIACA01
  000NEDIACA02
  NEDIACA03
  000NEDIACA04
  NEDIACA05
  NEDIACA06
  NEDIACA07
  NEDIACA08
NEDIACA09'.Replace("`n",',')
```

### As a single line
```PowerShell
$ComputerList = $computerNames.Split(',').TrimStart('_','0',' ').Replace('CA','-').Replace('AA','-')
```

### As an advanced function 

```PowerShell
function Optimize-List
{
  param(
    [Parameter(Mandatory = $true, ValueFromPipeline = $true, ValueFromPipelineByPropertyName = $true)]
    [String[]]$List
  )
  $CommaString = $List.Replace("`n",',')
  $CleanArray = $CommaString.Split(',').Trim('_',',','.','\','/','-','@',' ').TrimStart('0')
  Return $CleanArray
}
```

`Optimize-List -List $computerNames`
