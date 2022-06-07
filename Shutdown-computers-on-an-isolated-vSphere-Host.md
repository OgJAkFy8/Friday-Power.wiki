A few weeks ago we had an ESXi host become isolated.  That is a problem in itself, but we had to reboot the host.  Well this is where things started getting complicated.
- There were servers that were running on the host that needed to be shutdown before the host could be restarted.  
- We couldn't access the Host GUI
- We couldn't attach to it using PowerCLI
- There was a small window of time that was allotted to get the whole thing done.

We reached out to the customer letting them know that their systems would have to be shut down for a short time.  Most replied back 

This in itself is not an issue, but there was an .