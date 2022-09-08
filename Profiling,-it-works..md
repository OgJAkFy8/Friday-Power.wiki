The PowerShell Profile.ps1 that is.  The profile script is used to customize the environment you are working in. You can add commands, aliases, functions, variables, snap-ins, modules, PowerShell drives and or change to a specific directory every time you load your session.  The profile.ps1 is a script that allows you to save those customizations and more.

PowerShell has a total of five profiles that it pulls from, but we are only going to focus on the _Current User, Current Host_ otherwise known as "your" profile.
* All Users, All Hosts - $PROFILE.AllUsersAllHosts
* All Users, Current Host - $PROFILE.AllUsersCurrentHost
* Current User, All Hosts - $PROFILE.CurrentUserAllHosts
* Current User, Current Host - $PROFILE.CurrentUserCurrentHost
* Current User, Current Host - $PROFILE 


## Check and Create
There are probably a few ways to do this but let's start by seeing if you have a profile file created.  
```PowerShell
Test-Path -Path $PROFILE 
```
Another option would be to just create it if it doesn't exist
```PowerShell
if (!(Test-Path -Path $PROFILE)) {
  New-Item -ItemType File -Path $PROFILE -Force
}
```
Finally, just open the file in notepad.  This will allow you to view it, edit it and create a new one all at one time.
```PowerShell
Notepad $PROFILE
```
## Writing your first customizations
Now let’s start with something simple that most people do.  Change the directory.
In PS (PowerShell) the CD command is an alias for ```Set-Location```, so we are going to 
```PowerShell
Set-Location C:\Temp (or wherever you want)
```

Now add it to your profile script.  I am going to show you a couple ways to do it.
1.	Notepad $profile
a.	The just add the same command as you just use: Set-Location C:\Temp
b.	This sometimes may have issues saving. 
2.	‘Set-Location C:\Temp’ | Add-Content $Profile
a.	This will append it to the bottom of the profile script, so it will be the last thing to run.

When I started this series, (besides not having a real syllabus or appreciation for the amount of time it would take), I was planning to have a group of “Tools” that you could add to your profile, so they would always be available.  Little scripts like ```Get-FsmoRoleHolders``` or ```Ping-IpRange``` are handy, but not if you have to search for them.  Loading them with your profile allows you to have them at your fingertips.

Attached is the text file of the “Tool” box that has been started. Save the file as **H:\MyScripts\Profile\ISEO.Tools.psm1** 

Now from your PS console
```PowerShell
‘H:\MyScripts\Profile\ISEO.Tools.psm1’ | Add-Content $Profile
```

Exit PowerShell and restart it.  See if the tools have been loaded
```PowerShell
Get-module | Select ExportedCommands
```