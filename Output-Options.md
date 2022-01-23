Here are a number of different output examples.  Keeping in mind that these cmdlets can do more complex tasks or be more complex to use.  

**Note** about Parameters:
Even if a parameter is position based, it is best practice to use the parameter.  I try not to use short cuts or aliases, because I feel it is better for learning.  It does make your code longer.
* Example of position-based parameters (_Both are valid_): 
  * Write-Host "Hello World!" 
  * Write-Host -Object "Hello World!"  

Microsoft [Reference](https://docs.microsoft.com/) 
 
## Clear-Host
Clear-Host simply clears the screen
```PowerShell
Clear-Host
Clear # Alias
Clr # Alias

```

## Write-Host 
The primary purpose is to produce for-(host)-display-only output, such as printing colored text.  Although this is the most common output, it should be used for the specific task of displaying an output for user interaction.  

```PowerShell
Write-Host "My Username is: $env:USERNAME" -ForegroundColor Green
Write-Host -Object 'My Computer name is: ' -ForegroundColor Red -NoNewline 
Write-Host -Object $env:COMPUTERNAME -ForegroundColor DarkBlue -BackgroundColor Yellow
Write-Host -Object ('My', 'Homepath', 'is:', $env:HOMEPATH) -Separator ' ' -ForegroundColor Cyan
```
Suggested best practice is to use "Write-Verbose" instead.  This allows the user to choose if they want to see an output or not.

## Out-File 
The command itself is pretty self-explanatory, but to make it more useful you will want to add the switches.   
```PowerShell
Get-Alias | Out-File ..\Outputs\PS-AliasList.txt
Get-Alias | Out-File -FilePath ..\Outputs\PS-AliasList.txt -NoClobber # NoClobber prevents an existing file from being overwritten. This should thow an error.
Get-Alias | Out-File -FilePath ..\Outputs\PS-AliasList.txt -Append    # Adds the output to the end of an existing file.
Get-Alias | Out-File -FilePath ..\Outputs\PS-AliasList.txt -Force     # Force overwrites an existing file, even if read-only.
```

## Write-Output
As described by Microsoft: Writes the specified objects to the pipeline. If Write-Output is the last command in the pipeline, the objects are displayed in the console. 
```PowerShell
Write-Output (Get-Content -Path ..\Outputs\PS-AliasList.txt)
Write-Output -InputObject (Get-Content -Path ..\Outputs\PS-AliasList.txt) | ForEach-Object -Process {
  if($_ -notmatch 'Get')
  {
    Write-Host -Object $_ -ForegroundColor Red
  }else
  {
    Write-Host -Object $_ -ForegroundColor Green
  }
}
```

## Out-Gridview
Is the graphical output that makes reading easier.  It can also be used to select items to pass to another command.
> It has a lot more features that we explore, so Get-Help Out-GridView or Bing it
```PowerShell
Get-Printer | Out-GridView                     # As a display (Same as OutputMode None)
Get-Printer | Out-GridView -OutputMode Single  # As a Single selector
Get-Printer | Out-GridView -PassThru           # The PassThru parameter is equivalent to using the Multiple value of the OutputMode parameter.
```

## Export-Csv 
Converts objects into a series of comma-separated value (CSV) strings and saves the strings to a file
```PowerShell
Get-Alias | Export-Csv -Path ..\Outputs\PS-AliasList.csv.txt
```

# So now you can import the CSV as such
```PowerShell
$AliasData = Import-Csv -Path ..\Outputs\PS-AliasList.csv.txt
$AliasData.Name
```

## Out-Printer
A simple direct output to a printer.  There is no formatting, and it is a little tricky, because you need to know the exact name of the printer you want to use.  Of course, you could use Get-Printer or add " | Out-Gridview" to get the name. 
```PowerShell
$PrinterName = (Get-Printer | Out-GridView -Title 'Select the printer you want to print to' -OutputMode Single).Name
```
Another option would be to select the Default printer, but could be pointed to OneNote or PDF
```PowerShell
$PrinterName = Get-WmiObject -Query " SELECT * FROM Win32_Printer WHERE Default=$true" 
```

Whichever method you use to get the printer's name you can use it as such
```PowerShell
Get-History | Select-Object -First 50 | Out-Printer -Name $PrinterName
```


## Extra Information
Here are some nice to know outputs

### Out-Null 
Sends any outputs to nothing or null. A good use for this is when creating an empty file/folder
```PowerShell
New-Item -Name 'PS-Verbs.txt' -ItemType File -Force             # Try this first. 
$null = New-Item -Name 'PS-Verbs.txt' -ItemType File -Force     # Now this
```

### Out-Default 
```PowerShell
Is added automatically to the end of every pipeline. While Out-Default is not intended to be run directly by the end user, it can be.
Get-Process | Select-Object -First 5
Get-Process | Select-Object -First 5 | Out-Default
```

### Out-Host 
Is another one that is implied, but used to ensure the output is to the host
```PowerShell
Get-Service | Out-Host
Get-Service | Out-Host -Paging # This will error out if you are using it in the ISE. Use the plain PowerShell window
```

### Tee-Object 
Isn't so much an output, but it does allow you to save to a file or variable AND send to pipeline (if used as the last command it will output to console)
```PowerShell
Tee-Object -InputObject (Get-Verb) -FilePath ..\Outputs\PS-Verbs.txt          # Save to file and show on console
Get-History | Tee-Object -Variable TeeHistory | Out-File -FilePath ..\Outputs\PS-HistoryTee.txt    # Save to variable $TeeHistory (note: no "$") and save to a file
$TeeVerbs | Select -last 5 | Format-Table  # Call the variable
```

Another Tee-Object example saves ALL printers to variable and then saves only OneNote Printers to file
```PowerShell
Get-Printer | Tee-Object -Variable AllPrinters | Where-Object -Property Name -Match -Value 'One' | Out-File -FilePath ..\Outputs\OneNote-Printers.txt 
$AllPrinters # Call the variable
```

### Write-Progress 
Displays a progress bar in a PowerShell command window that depicts the status of a running command or script
```PowerShell
for ($i = 1; $i -le 100; $i++ )
{
  Write-Progress -Activity 'Search in Progress' -Status "$i% Complete:" -PercentComplete $i
  Start-Sleep -Milliseconds 50
}
```

### Special use outputs
These are helpful when you are writing longer scripts.
```PowerShell
Write-Debug -Message 'Debug' -Debug
Write-Error -Message 'This is an Error' -Category InvalidData
Write-Information -MessageData 'This is Information' -InformationAction Continue
Write-Verbose -Message 'This is Verbose' -Verbose
Write-Warning -Message 'This is a Warning' -WarningAction Continue
```

### Lastly 
As I wrote in the beginning that these cmdlets can do more complex tasks or be more complex to use here are a couple of examples.
The ```Out-Host -Paging``` flag doesn't work for _**powershell_ise.exe**_ and will throw a error. It only works in _**powershell.exe**_.

Another one is ```Out-file -append``` which adds the output to the end of an existing file. If no Encoding is specified, the cmdlet uses the default encoding. That encoding may not match the encoding of the target file.  So, you may have to force your encoding by using the "-Encoding" to specify the type of encoding for the target file. The default value is Unicode.


