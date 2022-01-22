There are two types and one that gets confused. ('"`) The Single ('), the Double ("), and the backtick (`)

Here are the variables used in the examples below
```PowerShell
$StringWithSpace = 'My Documents'
```
Start with single quotes
```PowerShell
'DIR#n#t$StringWithSpace' #Everything in the quotes is treated as a string
```

Change it to double quotes
```PowerShell
"DIR#n#t$StringWithSpace" #Allows you to put variables into your output string
```

The backtick example. Change the (#) to a (`) left of #1 on the keyboard
```PowerShell
"DIR`n`t$StringWithSpace" #The backtick changes the 'n' to a 'newline' and 't' to a 'tab' character
```

The backtick has number of functions, but for now just know it is an escape character and mostly used as  
`n = New line (ASCII 13)
`t = Tab (ASCII 9)

The Backtick (`) operator is an escape character or word-wrap operator.  
The later I am not a fan of because, it is not always clear if it is a single quote, a spec on your screen or dead pixel. It isn't always clearer in print, like a PowerShell textbook.

```PowerShell
"`$IsAString2`tis`t$StringWithSpace"

"This `"string`" `$uses `r`n Backticks '``'"
'This "string" $uses {0}{1} Formatting {2}' -f "`r","`n","'``'"
```
As used as above it is an escape character 
`n = New line (ASCII 13)
`t = Tab (ASCII 9)
`r = Carriage Return (ASCII 10)

It is also called word-wrap operator and used when you need to write a script on multiple lines for easy reading. Often used with online examples. 
But there are better ways to handle these situations.
So, this:
Get-Printer | Select-Object -Property * | Select-Object Name,Type,PrinterStatus

Can become this:
Get-Printer `
| Select-Object `
 -Property * `
| Select-Object Name,Type,PrinterStatus

Or you can use the '|' pipe to separate lines:
Get-Printer | 
  Select-Object -Property * | 
  Select-Object Name,Type,PrinterStatus

And for our Ping-IpRange example
Ping-IpRange -First3Octets 192.168.0 -FirstAddress 0 -LastAddress 10

Could be:
$Splat = @{
  First3Octets = '192.168.0'
  FirstAddress = 0
  LastAddress  = 5
}
Ping-IpRange @Splat

Remember this is about making the code more readable with shorter lines.