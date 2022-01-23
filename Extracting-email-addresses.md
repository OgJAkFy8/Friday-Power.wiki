Last week I needed to get everyone's email address as a semicolon separated list. 
I didn't want to waste time stripping off the names, spaces, special characters. So, I expanded the email group in the Outlook "To" line and got a list that looked like this:   

``` 
Desktop <a@mail>;Documents <b@mail>;Downloads <c@mail>;Favorites <d@mail>;Links <e@mail>;Music <f@mail>;OneDrive <g@mail>;Pictures <h@mail>;Saved Games<i@mail>;Searches <j@mail>;testfile<k@mail> 
```


## The Plan 
1. Add contacts to a variable
   1. Because it easier to work with, but not necessary as you will see in the end.  
1. Convert the list to an array 
1. Loop through the array and make changes to the item 
1. Rebuild the ";" separated list 

**Create a variable**   

Select the list from a group and put it in a variable by surrounding the whole list with quotes 
$variable = 'data' 
or $variable = ('data') 
```PowerShell
$Contacts = 'Desktop <a@mail>;Documents <b@mail>;Downloads <c@mail >; Favorites < d@mail >;Links <e@mail>;Music <f@mail>;OneDrive <g@mail>;Pictures'
```

**Convert to array**   

$arrayContacts = $Contacts.Split(';')

**Loop and modify**  

Pass the array by pipeline to a ForEach-Object statement loop (For Loop).  
Inside the loop the item will be split in two on the '<' and take the second part for a trim of spaces and '>'
```PowerShell
$emailaddresses = $arrayContacts | ForEach-Object -Process {
  $_.split('<')[1].trim(' ','>') 
}
```

**Rebuild the string**  

Join it back for use in the Outlook "TO:" line   
$emailaddresses -join ';'  

## As a singleline  
Or we can do all that at once.  Using an Foreach-object alias (%) to make it shorter  
```PowerShell
($Contacts.Split(';') | % {$_.split('<')[1].trim(' ','>') }) -join ';'
```

## As a function    
```PowerShell
function Pop-EmailAddress
{
  <#
      .SYNOPSIS
      Extracts the email addresses out of a list from outlook.
  #>
  [CmdletBinding(SupportsShouldProcess)]
  [Alias('Extract-Emails')]
  param(
    [Parameter(Mandatory = $true, ValueFromPipeline, HelpMessage = 'List of contacts in Outlook Address bar')]
    [String[]]$Contacts
  )
  $emailaddresses = @()
  # Split the list into an array, so we can loop through it
  $arrayContacts = $Contacts.Split(';')

  # Then we pass it by pipeline to a ForEach-Object statement 
  ForEach($Contact in $arrayContacts) 
  {
    $emailaddresses += $Contact.split('<')[1].trim(' ','>')
  }

  # Join it back for use in the Outlook "TO:" line
  $results = $emailaddresses -join ';'

  Return $results
}
```

### Now you can do this
```PowerShell
'Desktop <a@mail>;Documents <b@mail>;Downloads <c@mail >; Favorites < d@mail >' | Pop-EmailAddress
```

or with the alias
```PowerShell
Pop-EmailAddress -Contacts $Contacts
```

