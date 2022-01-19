To see if it contains a series of characters
```PowerShell
$LongStringListOfFolders.Contains('Desktop')
$LongStringListOfFolders.EndsWith('Desktop')
$LongStringListOfFolders.StartsWith('Desktop')
```

### Converting a string to an Array
Right now, "$LongString" is a long string.  Everything between the quotes is one string.
```PowerShell
$LongStringListOfFolders[5]             #See what that gives you
```

But it looks like a list.  


We are going to , so to get the word "Music", you can't just type $LongString[5].
#Convert a string list to an Array, then we have access to each item between the ',' as an individual string.
#Of course, Arrays are another topic, so we will leave it here.
$LongStringListOfFolders.split(',')[5]  #Now try it again

#But having access to an array means that all that stuff we did before, still works. 
$LongStringListOfFolders.split(',')[5].EndsWith('sic')

'My '+$LongStringListOfFolders.split(',')[5]

$LongStringListOfFolders.split(',')[5].Replace('sic','zak')
