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


***
 ### Declaring a variable 
```
<#1. Always use the $, for both declaring and using a variable
$number = 61742
2. Spaces do not matter in Powershell
$number=6142
3. Variable substitution is the same as in Python
$number - 1
4. You can create multiple variables in the same line
$var1,$var2 = 6555, -1
#>
```
***


### Automatics variables 

```
automatic variables exist in powershell 
$_    - current object in current programs  ( older version use $PSITEM)

$args - anything that is undeclared 

$input- 

$PROFILE  - contains the full path of the powershell profile of for the current user 
$null - it's the null object , aka the void  , can set variables to equal null ( basically a blackhole)
$true = value equals true 
$false = value equals false    use to see if something is either true or false 

( Enviromental variables) 
system wide variable- owned an maintained by your OS , loaded upon startup of 
Enviromental ( $HOME) 
$HOME    ----- C:\Users\student
$env:HOMEPATH    ---------\Users\student
```


### Integers 
```
[int]$int = 42
$int.GetType().name
Int32

 
 [string]$string = 'baloon'
$string.GetType().name
String


PS C:\windows\system32> [int]0xFF
25
```

***

### ARRAY

```
$array=@()           to create an array    # to check do   ($array.GetType().basetype.name)
$numbers_arr= 4,5,6
[array]$blank_array = "" ( need to assign it some value or it wont work so assign empty space )

 $array.count 
 if ($array.count -eq 0) {write-host "empty like my mind"}
$array +=69

_____________________|
$x = "waifu is lifu" |
$array -is [array]   |
True                 |
_____________________|


Strings array -


polymorphic array -
$poly_arr = (Get-ComputerInfo),"helpme, i'm trapped" , 6472 
$poly.arr.count      ( equals 3 cause it's saving each output as only 1 ) 
$poly.arr
$poly.arr[1]    to reference an element in a array so i want  to get "i'm trapped,"   
or
$poly_arr |Select-Object -Index 2 to find the 3rd value 

________________________________________________________________________________
$seq_nums= 4..50

PS C:\windows\system32> $seq_nums
4
5
6
7
......
50

$seq_nums[-1]
50
____________________________________




_______________________