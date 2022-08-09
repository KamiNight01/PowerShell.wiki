# POWERSHELL


***
### RECURSE

```
switch paramaeters : boolean in nature. when used the parameter is turned on
#otherwise it'xs off by default  
#-recurse    - is boolean 
looks through the C directory to find all files ending in .evil recursively)
get-childitem alias:ls (finds alias for that specific command or alias entered, for us ls stands for get-childitem)
when looking at stackoverflow if a variable or thing does not make sense run get-alias "command" to find the alias
most powershell programmers are good with aliases and you arent dumbass
```

***
### Parameters 
```
Get-ChildItem -path C:\ -recurse -filter *.pf -name 
#switch paramaeters : boolean in nature. when used the parameter is turned on
#otherwise it'xs off by default  
#-recurse    - is boolean 
Get-Childitem -recurse -filter *.pf C:\ -name
get-service -name Power,Dnscache

Get-ChildItem -recurse c:\Windows\System32\Drivers
gci -rec C:\WIndows\System32\drivers       #( shortens it ) 


#powershell views  parameters set as a  the paramter like get-service  and you can use -computername to get a specific name. 
#positional parameter are paramater wthat are fixed in positions. 
#comman paramters are given all types.
 # all alias are stored in $alias  so if you do $alias:man  show you what it does 

```

***

### GET
```
 #display a list of windows firewall rules
 get-newfilewallrules

 # get-alias show  you the list of all set aliases.
  get-alias -name dir
  #set a new alias  dora that runs the command explorer.exe
  set- alias dora explorer.exe
   #delete the alias dora 
  del alias:dora 
  #set alias only sets non-persistant  so you need to set it in profile to have them persist thorught power boot.

```