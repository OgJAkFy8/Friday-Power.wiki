A few weeks ago we had an ESXi host become isolated.  That is a problem in itself, but not what we are going to focus on today.  The fix action was to reboot it.  Well this is where things started getting complicated.  We found that we couldn't use any of the normal options to get to the vSphere and perform a bulk shutdown of the servers still running on it.

- We couldn't access the Host GUI
- We couldn't attach to it using PowerCLI
- The CLI commands were not working

The option that was working was to RDP into each server and perform a shutdown.  This would have been fine, if more of the customers were willing to help or we had a larger window of time or more people.

As they say, "PowerShell to the rescue".  Or at least someone might say it.

I was able to use the following cmdlets:
```PowerShell
Test-NetConnection
Stop-Computer 
```

The first to make sure that the systems were up and be able to see when they went offline.  The second to actually shut the machines off.








PROBLEMS WITH STOP-COMPUTER
RPC Server is unavailable

Error Message: The RPC server is unavailable. (Exception from HRESULT: 0x800706BA)
Cause: Firewall blocking the WMI / RPC command.
Solution: Turn off the firewalls, alternatively, open just the RPC ports 135 and 445.