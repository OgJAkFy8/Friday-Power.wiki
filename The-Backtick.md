Escape Sequence

The backtick is an escape character for special characters as in the table below.  
| Escape Sequence | Use |
|----------------|---|
|`n |	new line |
|`r |	carriage return |
|`t |	horizontal tab |
|`v |	vertical tab space |
|`0 |	This denotes null character |
|`a |	This is for alert (Sound on Speaker) |
|`b |	This denotes backspace |

Here are a couple of outputs.  The preferred method is to use '-f' formatting
```PowerShell
"This `"string`" `$uses `r`n Backticks '``'"
'This "string" $uses {0}{1} Formatting {2}' -f "`r","`n","'``'"
```
The Backtick (`) operator is also word-wrap operator.  Which I am not a fan of because, it is not always clear.  I can look like a single quote, a spec on your screen. It isn't clearer in printouts. It is often used when you need to save screen real estate such as with online examples Or to help make your code more readable.  

So, this:
```PowerShell
Get-Printer | Select-Object -Property * | Select-Object Name,Type,PrinterStatus
```
Can become this:
```PowerShell
Get-Printer `
| Select-Object `
 -Property * `
| Select-Object Name,Type,PrinterStatus
```
Of course, this works, but the preferred method would be to use the '|' pipe to separate lines:
```PowerShell
Get-Printer | 
  Select-Object -Property * | 
  Select-Object Name,Type,PrinterStatus
```
And for a cmdlet like
```PowerShell
Test-NetConnection -ComputerName github.com -TraceRoute -InformationLevel Detailed -ErrorAction Stop
```
Could be:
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