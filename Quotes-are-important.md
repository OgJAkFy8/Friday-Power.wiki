There are two types and one that gets confused. 
```
('"`) The Single ('), the Double ("), and the backtick (`)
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

The Backtick