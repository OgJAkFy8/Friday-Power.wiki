### What is a string? 
A string is a series of characters. See the examples below.  I am going to put all of them in single quotes (More on this later)
```PowerShell
'NEDIAC'
'My Documents'
'     This string has 5 spaces at each end.     '
'3.14'
'42'
'DIR#n#t$IsAString2'
'Desktop,Documents,Downloads,Favorites,Links,Music,OneDrive,Pictures,Saved Games,Searches,testfile'
```
### What is a variable? 
A type of code (Designated by a $ in PowerShell) that can be assigned different values.  

We can work with the strings above, but they do become limiting when used in a static sentence.  
```PowerShell
Write-Host "My car is blue."
```
Of course, it prints "My car is blue" to the screen, but what happens when your car is not blue or that you have a blue bike?  Using variables, we are able to create a sentence that can be changed on the fly.  
```PowerShell
$vehicle = Read-Host 'What do you drive?'
$vehicleColor = Read-Host 'What color is it?'
Write-Host "My $vehicle is $vehicleColor."
```

### Assigning the strings to variables
This is easy, but there are a couple things to keep in mind.
1. Use meaningful variable names, when possible
1. Be mindful of how you assign the variable. Not all quotes are equal.

```PowerShell
$IsAString1 = 'NEDIAC'
$IsAString2 = 'My Documents'
$IntNotAstring = 1024
$Sentence = '     This string has 5 spaces at each end.     '
$Pi = '3.14'
$TheAnswer = '42'
$Quotes = 'DIR#n#t$IsAString2'
$LongStringListOfFolders = 'Desktop,Documents,Downloads,Favorites,Links,Music,OneDrive,Pictures,Saved Games,Searches,testfile'

```

After running the above code, you can call each variable and they should be what was assigned.
```PowerShell
$IsAString2
$Sentence
$Pi
$TheAnswer
```

### How do you know if you have a string? 
Test it using "Get-Member".  Simply Pipe ('|') the string/variable to Get-Member.   
```PowerShell
$IsAString1 | Get-Member
```
The first line returned should have "TypeName: System.String"
For comparison, do the same with $IntNotAstring
```PowerShell
$IntNotAstring | Get-Member #Note the first line
```

Run the Get-Member again on our string variable.  All the methods that you are able to use with the string are listed, as well as all of the properties.
```PowerShell
$IsAString1 | Get-Member
```
Now that we have verified, we are working with strings we can get started.

### Working with Strings

The **Trim** command removes unwanted characters off the ends. By default, it is spaces.
```PowerShell
$Sentence.Length                    #Get the length
$TrimmedSentence = $Sentence.Trim() #Now trim the ends and store it to a new variable
$TrimmedSentence.Length             #Check the new length
```

We can do the same as above but not create a new variable.  This is helpful when you don't want to change the original data or the task is small enough that creating another variable would make things more complex for no gain.
```PowerShell
$Sentence.Trim().Length  

#Here is a computer name string with a space in front and the domain.
' ComputerName.company.com'.TrimEnd('.company.com').TrimStart()   

#Maybe you need to get rid of a bunch of different characters on the front
'####___+++,,,,,,ComputerName'.TrimStart('#','_','+',',')         
```

Functions can be combined too.  For instance, we can remove the spaces from the sentence and correct it at the same time. The **$sentence** is a string with 5 spaces on either end. The sentence states that it has five spaces.  We need to remove the spaces and changed the wording.
Use the **trim** and **Replace** method.
```PowerShell
# Trim the ends and replace "5" with "0"
$Sentence.Trim().Replace('5','0')

#Same as above, but assigning it to a new variable 
$NewSentence = $Sentence.Trim().Replace('5','0')
```

Here is another manipulation using the variable **$TheAnswer** which currently equals '42'
```PowerShell
$NewSentence.Replace('0',$TheAnswer)
```

There are some problems that we need to address. First, is that it doesn't have 42 spaces, so we should correct it.  
To do that we are going to have to add 42 spaces by typing ' ' 42 times. 
```PowerShell
$NewSentence = "                                          This string has 42 spaces at each end.                                          "
```

That works, but not really the best option.  A better way is to multiply a string of spaces (' ') times 42.  
```PowerShell
' '*42 # it is that simple
```

Now that we have "spaces" we need to add (concatenate) them to our **$NewSentence** String
```PowerShell
(' '*42)+$NewSentence+(' '*42)
```

And to continue on, we are going to assign the 42 spaces to a variable named $Pad and then change the sentence with **replace**
```PowerShell
$Pad = (' '*42)
$Pad+$NewSentence.Replace('0',$TheAnswer)+$Pad
```
__There are some other ways to do the same thing, but this should give you an idea.__

## Adding strings together
Is just concatenation as you saw in the last example.  Take the following
```PowerShell 
$Pi = '3.14'
$TheAnswer = '42'
```
Together you would expect 3.14 + 42 = 45.14

Let's add them together ``` $Pi+$TheAnswer ```.  Did you get what you expected? Or did you get '3.1442'?

The reason for this is that the two variables are strings and seen to the computer as **three point one four** and **forty-two**. Not, 3.14 and 42, so we have to convert them into numbers (integers and floating-point decimals).
```PowerShell
[float]$Pi+[int]$TheAnswer

#OR

$Pi = [float]$Pi
$TheAnswer = [int]$TheAnswer
$Pi+$TheAnswer
```
