There are two types and one that gets confused. 
```
('"`) 
The Single ('), the Double ("), and the backtick (`)
```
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

The backtick example.  Change the (#) to a (`) left of #1 on the keyboard
```PowerShell
"DIR`n`t$StringWithSpace" #The backtick changes the 'n' to a 'newline' and 't' to a 'tab' character
```
More on the Backtick click [Here](https://github.com/OgJAkFy8/Friday-Power/wiki/The-Backtick)