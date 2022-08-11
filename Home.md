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


________________________________
normal /traditional array --> $array - 1.2.3
ps Interp:
{1,2,3}
Human view :
1,
2, 
3

$array[1] = 2
____________________________________________

ARRAYS 
Nested/jagged array  --> $nested = @,1,$array,#

Ps Interp:
{@,!,{1,2,3},#}
human view:
@, $null, $null
!, $null, $null
1, 2,     3,                           #null is used as void space so if you try to get the value where null is you'll get error
#, $null, $null

nested[2]=123
$nested[2][1] = 2
$nested[2][2] = 3
$nested[3][1] = $errpr

_________________________________________________________________________
multi-dimnesional --> $multi = tri, square, $nested, cir

ps interp:
{tri, square, {@,!,{1,2,3},#},cir
HUman View :
tri, $null
square, 

@        , !,1, #
             2,
             3,
cir


multi[2] = @,!,{1,2,3},#
$multi[2][2] = 1,2,3
$multi[2][2][1]= 2
$multi[2][2][2]= 3

$multi [1][2][3] = $error

--------------------------------   actual interpretation 
HUman View :
tri,    $null $null $null
square, $null $null $null 
@,      !,    1,    #
$null   $null 2,    $null
$null $null   3,    $null
cir     $null $null $null 
-------------------------------
#>

```
***
 ## PIPELINES
```
get-service when ran does  get-service | out-default
get-service |format-table *
get-service | get-member ( shows all method properties of the object) for the get-service all the method and properties 
Get-Member -InputObject Get-Service ( get-s more object that are more specific to methods you cna use plus -options

Get-Service bfe | Get-Member gets the service and then the member assiciated with it 

(Get-Service bfe).startType     (- get's the start type of the service bfe)
 automatic
(Get-Service xblgamesave).stop()    - stops the specified service.

Get-Service |Format-Table name, status
  
formats to shows only the services name and status 



Get-ChildItem |Sort-Object -Property extension | Format-Table -GroupBy extension     - groups it by it's different extension like (.txt .dlls .dat cpl )



 Get-Service |  Get-Member    - shows you all the -protperty options available for get-service command 

Get-Service | Sort-Object -Property status   - sorts based on the status of the service going from stopped first to them  running



Get-Service | Sort-Object status, name       ----sorts based on status then on name 



"1", "7", "10", "8" , "2" , "3" |Sort-Object

 outputs in ascii order 

"1", "7", "10", "8" , "2" , "3" |Sort-Object -Property {[int]$_ }

 outputs in int as it was told to sort in that order

 "1", "7", "10", "8" , "2" , "3" |Sort-Object -Property {get-random}   or  1..100|Sort-Object -Property {get-random}

  sorts randomly 

  __________________\

  Get-Service |Where-Object {$_.status -eq "running" }   gives you only the running services 

  Get-Service | Select-Object -First 10


  Get-Process svchost  |  Select-Object -ExpandProperty handles  or ( get-processs svchost).handles   #(gives you jsut the handles without the delimiter at top 
  Get-Process svchost  |  Select-Object handles -gives you the delimter name so you cant iterate though this.




  Get-Process |Sort-Object | Select-Object -last 10 |Format-Table processname , starttime
   gives you the  10 longest running process

   Get-Process | Where-Object processname -ne "Idle" 
    |Sort-Object starttime | Select-Object -last 10 |Format-Table processname , starttime




    1, 12, 12, 1, 2, 12, 12, 14, 4, 6, 7, 8, 9 ,12 |Sort-Object |Get-Unique  
    unique command needs to be sorted first before it can be checked for unique variables 

  _____________________________

difference between write-host and write-output

function fruit-host{
write-host "apple"
write-host "orange"                     - outputs in the order it was declared 
write-host "banana"
}

function fruit-output {
write-output "apple 
write-output " orange"              - outputs in alphabetical order since it was fed through an pipeline that sorts it  aplhabetical 
write-output "banana"
}

```


__________________________________________________________________________________________________________________________________________
```


FORMAT

Get-Command -verb format
-----------     ----                                               -------    ------                                                                                                                                                                        
Function        Format-Hex                                         3.1.0.0    Microsoft.PowerShell.Utility                                                                                                                                                  
Function        Format-Volume                                      2.0.0.0    Storage                                                                                                                                                                       
Cmdlet          Format-Custom                                      3.1.0.0    Microsoft.PowerShell.Utility                                                                                                                                                  
Cmdlet          Format-List                                        3.1.0.0    Microsoft.PowerShell.Utility                                                                                                                                                  
Cmdlet          Format-SecureBootUEFI                              2.0.0.0    SecureBoot                                                                                                                                                                    
Cmdlet          Format-Table                                       3.1.0.0    Microsoft.PowerShell.Utility                                                                                                                                                  
Cmdlet          Format-Wide                                        3.1.0.0    Microsoft.PowerShell.Utility                                                                                                                                                  

 MEASURE     - anything that has a countable property 
 Get-ChildItem |Measure-Object length


 Get-ChildItem |Measure-Object length -average -Maximum -Minimum -Sum 


Count    : 4327
Average  : 425389.918881442
Sum      : 1840662179
Maximum  : 144534560
Minimum  : 33
Property : length


'what is the answer to life, the universe, and everything?' > test.txt
$before = Get-childitem
'42' > test.txt
$after = Get-childitem 

 compare-object $before $after -property length, name



```

***


### OBJECT 
```

 something that have attribs and behaviors 


 ## create new object ising new object
 $mycar = New-Object object 
 ## adding properties using add-member
 add-member -MemberType NoteProperty -Name color -Value "blue-Gray Green Purplish thing" -InputObject $mycar
 
 ##adding using shortened parameters 
 Add-Member -MemberType NoteProperty -Name make  -Value "Toyoda Forvolet" -InputObject $mycar
 ##adding using positional parameters
 Add-Member -InputObject $mycar NoteProperty Model "Model Cherokee Sport Roadster X sport maxinus"
 ##adding through the pipeline
 $mycar | Add-Member NoteProperty Cab "big", "very big like a obese american"
 Add-Member -MemberType ScriptMethod -Name Read -Value {"I'm not entirely sure  this book is rated X"} -InputObject $mycar
 Add-Member -MemberType ScriptMethod -name Cook -Value {"hope the oil is human-friendly in this deep fryer"} -InputObject $mycar
 Add-Member -MemberType ScriptMethod -Name Drive -Value { "i dont know i havent mastered it yet"} -InputObject $mycar
 Add-Member -MemberType ScriptMethod -Name Script -Value {"give me all the binary i love treading over it"} -InputObject $mycar

```


***


 
```
 ## create new object ising new object
 $mycar = New-Object object 
 ## adding properties using add-member
 add-member -MemberType NoteProperty -Name color -Value "blue-Gray Green Purplish thing" -InputObject $mycar
 
 ##adding using shortened parameters 
 Add-Member -MemberType NoteProperty -Name make  -Value "Toyoda Forvolet" -InputObject $mycar
 ##adding using positional parameters
 Add-Member -InputObject $mycar NoteProperty Model "Model Cherokee Sport Roadster X sport maxinus"
 ##adding through the pipeline
 $mycar | Add-Member NoteProperty Cab "big" "very big like a obese american"
 Add-Member -MemberType ScriptMethod -Name Read -Value {"I'm not entirely sure  this book is rated X"} -InputObject $mycar
 Add-Member -MemberType ScriptMethod -name Cook -Value {"hope the oil is human-friendly in this deep fryer"} -InputObject $mycar
 Add-Member -MemberType ScriptMethod -Name Drive -Value { "i dont know i havent mastered it yet"} -InputObject $mycar
 Add-Member -MemberType ScriptMethod -Name Script -Value {"give me all the binary i love treading over it"} -InputObject $mycar
```

***
### comparision Operator 

```
CONDITIONALS
 ______________________
"abc" -eq "abc" , "def" (always compare to the LEFT)
"abc", "def" -ne "abc" (returns "def")
7, 8, 9 -gt 8 (returns 9)
7, 8, 8 -lt 9 (returns 7, 8)
5, 6, 7 -ge 6 (returns 5, 6)
5, 6, 7 -le 6 (returns 5, 6)
"Inky" -like "*" (returns true)

______________________________________


 LIKE
 ____________
 "inky" -like "*"   ( will be true )
 "blinky" -like "Bl?nky"    - true ( since ? means any one character)
 "pinky -like "[L-Q]inky"   pinky like any charcter between l-q so it will be true 
 "clyde" - like "[ABC]lyde"   - clyde like anything that's [abc] lyde so true 

NOTLIKE 
"inky" -notlike "*"   -false since it's equal to anything 
"Blinky" -notlike "blin?ky"    -true 
"pinky" -notlike "[A-F]inky" so= since it doesnt fall on the the  range it's true that's it's not like 
"clyde" -not like "[DEF]lyde"     true 


MATCH
$text = "Your account username is ACE4495"
$pattern = '([A-F]{3})(\d{4})'    #true 
$text -match $pattern

CONTAINS

$ghosts = 'inky','blinky', 'pinky', 'clyde'
$ghosts - contains 'pinky'       #true

IN
$ghosts = 'inky','blinky', 'pinky', 'clyde'
'pinky' -in $ghosts

```


***

## WHERE
WHERE OBJECT:
```
 #displays only tyhe servies with th estatus running 
 Get-Service |Where-Object{$_.status -eq 'running' }
 #shows txt fles with size greater than 100
 Get-ChildItem *.txt |Where-Object {$_.length -gt 100} 
 # displays all processin whise company names begin with micro 
 Get-Process |Where-Object {$_.Commpany -like 'micro*'} | Format-Table name, description, company
 ```
___________________________________________________________________________________________________________

***



____________----__-_--_-___-------------_____-_-___---____----_______---------------------______----
### FUNCTIONS 
```

 function <function name> { <function code goes here }
  function Hello-world {"hello word"}


 when a function is delcared, it only exists for the individual powershell session.script 
 so tghet are stired withing 'function' os drive, - since they are in a ps drive, we can list what functions can do 

 
 Get-Content function:Hello- World
  to declare a function witrh an parameter  to pass, heres the syntax 
  fuction <function name> ($paramter) { function code gaes here }



  function basic-param(value) {
        if (value) {

               write host "the paramtert is $value" - foregroundcolor green -nonewline
            }
            else {
                write-host " there is no paramter being passed" - foregroundcolor Red 
            }
         }

```

______________________________________________


 ###PARAMETER 
----------

```
 to declare/ create a function that contains default values, heres the syntax: 

 function <function name> { 
 param(
    $Parameter1='<Default value>',$Parameter2='<Default Value>'

here's a function whose parameters contains default values: 
function Default-params {
    param(
        $Parameter1='90',$Parameter2='65535'
        )
            "the parameters passed are $Parameter1 and $parameter2"
}
    



MANDOTORY PARAMETERS:
---------------------


([string]::Isnullorwhitespace($param)     --------------- very imporant 





### advanced functions 
 to declare.create a function that contains a mandatory parameter, heres the syntaxL 

 function help-Params { 
 param(
 [Parameter(Mandatory=$true, helpmessage= " type in a number")]
 [int]$param
    )
    "the Argument is `"$param`" was mandatory for the parameter"

    }

```




_________________________________________________________________________________________________________________