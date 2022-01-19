Using the following
* Trim
* TrimStart
* TrimEnd
* Replace

### Sample list 
That needs to be fixed.  This is what a list might look like if you were to copy and paste some computer names.
Computer Names
BLUSTRAA01 
  ___BLUSTRAA02 
  BLUSTRAA03 
  ___BLUSTRAA04 
  BLUSTRAA05 
  ___BLUSTRAA06 
  BLUSTRAA07 
  ___BLUSTRAA08 
  000BLUSTRAA09 
  ___0000CHIDIACA01 
  000CHIDIACA02 
  CHIDIACA03 
  000CHIDIACA04 
  CHIDIACA05 
  CHIDIACA06 
  CHIDIACA07 
  CHIDIACA08 
CHIDIACA09 

Once you do that you need to **Wrap** the data in the following
```PowerShell
$computerNames = '
  ___0000CHIDIACA01 
  000CHIDIACA02 
  CHIDIACA03
'.Replace("`n",',')
```

Now you can clean it up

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
