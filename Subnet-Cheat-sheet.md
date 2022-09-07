## Subnets 
Stop asking the Network guys, they have to look it up too.  We have all been there.  Seeing a /20 and trying to remember 255.255.0.?  Well it is time we fixed that with something I have wanted to do for a while, but it has been sitting in a Text file for the longest time.  I wanted to create a cheat sheet for those Subnetting question, but also wanted to have it available quickly.  Since I often have a PowerShell window open most of the time with my **Friday-Power** tools loaded, I thought I would add another tool.

This isn't going to go into the building of the script, you can look at it.  It is pretty simple for the most part.  It uses JSON and a loop, a Switch and a couple of if statements.  The rest is just an output which could be done many different ways, but I wanted to be able to filter the output and if you were looking for a specific subnet, it will show the whole class, but the specific one would be highlighted.  That way you can see one above and one below.  Something that I find helpful.

This tool is called ```Show-Subnet``` and it is a quick little script that will help you find the subnets and CIDR or Class.  It is light weight, so it isn't a calculator, but more of a _"Searchable"_ cheat sheet.

## The Help file 
The script returns the CIDR, Subnet, Total Address and Class based on parameters selected. The selection is controlled by two parameters which are      Filter (How you want to filter the output either CIDR, Subnet or Class) and Value (for example: a CIDR 24 or Class A)

**EXAMPLE 1**   
_Default returns all of the information_   
```PowerShell
Show-Subnet
``` 
   
**EXAMPLE 2**   
_Displays the filtered information_  
```PowerShell
Show-Subnet -Filter CIDR -Value 20
```

**OUTPUT (Example 2)** 
```PowerShell
Class B
CIDR  Subnet          Total Addresses 
/16   255.255.0.0     65,534          
/17   255.255.128.0   32,766          
/18   255.255.192.0   16,382          
/19   255.255.224.0   8,190           
*** /20   255.255.240.0   4,094 ***          
/21   255.255.248.0   2,046           
/22   255.255.252.0   1,022           
/23   255.255.254.0   510  
``` 

## Find it 
Find the [script](https://github.com/OgJAkFy8/Friday-Power/blob/main/Scripts/Show-Subnet.ps1) or the whole [Toolset](https://github.com/OgJAkFy8/Friday-Power/blob/main/Modules/OMCS.Tools.psm1) 
