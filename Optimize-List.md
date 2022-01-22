I had a list of computers that was pulled from a log, but due to the way it was formatted, it needed to be fixed for easy reading.

## The Plan 
1. Add list of computers to a variable
   1. Because it easier to work with, but not necessary as you will see in the end.  
1. Convert the list to an array 
1. Use Trim, TrimStart, TrimEnd and Replace to get the output I want   
1. Process
   1. Show steps
   1. Show single line
   1. Show function


The data that needs to be fixed.  
This is what a list might look like if you were to copy and paste from a spreadsheet, log or unformatted file.
```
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
```

Start by assigning the list to a variable   
$variable = 'data' 
or $variable = ('data') 
```PowerShell
$computerNames = ('  ___0000CHIDIACA01 
  000CHIDIACA02 
BLUSTRAA05 
___BLUSTRAA06 
  CHIDIACA03')
```

Replace the "newline" (`n) with a comma (,)
```PowerShell
$List = $computerNames.Replace("`n",',')
```

Convert to array
```PowerShell
$ArrayList = $List.Split(',')
```

Now you can clean it up.
Remove the '_',0 and ' '(space) from the front and Replace the CA and AA with a '-' (dash)
```PowerShell
$ArrayList.TrimStart('_','0',' ').Replace('CA','-').Replace('AA','-')
```

## As a single line
```PowerShell
$computerNames.Replace("`n",',').Split(',').TrimStart('_','0',' ').Replace('CA','-').Replace('AA','-')
```

## As a function 

```PowerShell
function Optimize-List
{
  param(
    [Parameter(Mandatory,HelpMessage = 'As an Array', ValueFromPipeline, ValueFromPipelineByPropertyName)]
    [String[]]$List
  )
  $trimmings = ('_',',','.','\','/','-','@',' ')
  $CommaString = $List.Replace("`n",',')
  $CleanArray = $CommaString.Split(',').Trim($trimmings).TrimStart('0')
  Return $CleanArray
}
```
### Now you can do this  
`Optimize-List -List $computerNames`  
or 
```PowerShell
'  ___0000CHIDIACA01 
  000CHIDIACA02 
BLUSTRAA05 
___BLUSTRAA06 
  CHIDIACA03' | Optimize-List
```


