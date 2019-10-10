##  Identified and prioritised objectives.
|s.no|objectives|
|----|----------|
|1|safety|
|2|user friendly|
|3|portability|
|4|semi automatic|
|5|cost|
## weightage for selective objectives.
|objectives|weightage|
|----------|---------|
|safety|9|
|user friendly|8|
|portability|7|
|semi automatic|5|
|cost|4|
## pugh chart
|objectives|design 1|design 2|design 3|design 4|
|----------|--------|--------|--------|--------|
|safety|++|datum|-|-|
|user friendly|+|datum|+|+|
|portability|0|datum|0|+|
|semi automatic|+|datum|-|+|
|cost|-|datum|+|-|
|+score|31|0|13|21|
|-score|4|0|15|14|
|total|27|0|-2|7|
### The best concept selected is design 1 i.e single twist wrapping.
![](https://github.com/a-division-2019-20-odd/Repo-11/blob/master/20191003_123421.jpg)


# Justification chart

| Design no|Objectives|score given|justification|
| ---------|----------|-----------|-------------|
|   1      | Safety   |    18   |no heating techniques are used so more safer             |
|          |  User friendly| 8  |only one command completes the process|
|          | Portability|  0      |equippments are placed externally so less portable|
|          | Semi automatic|  5  | process is fully automatic in the 1st machine            |
|          | Cost          |   -4  | dc motors are more so cost may be little more            |
|    2     | safety        |  Datum    |             |
|          |  User friendly| Datum     |             |
|          | Portabilty    | Datum     |             |
|          | Semi automatic| Datum     |             |
|          | Cost          | Datum     |             |
|     3    |  Safety       |   -9       |less safer because heating bar is used   |
|          | User friendly |    8       |machine works easily|
|          | Portabilty    |    0       | less portable|
|          | Semi automatic|     -5      |we have to use human power to load the chocolate|
|          | Cost          |    4     |only the expense is for heating bar|           
|   4     | Safety        |    -9        |     heating bar is used so not safe        |
|          | User friendly |     +8       | machine esier for work|
|          | Portabilty    |      +7      |     machine is more portable becuse of use of standard components        |
|          | Semi automatic|     +5       |        ther is no human power required for loading of materials     |
|          | Cost          |     -4       |cost is more because of use of standard compounds |





# Clustring of subfunctions and functions in glass box and function tree

![](https://github.com/a-division-2019-20-odd/Repo-11/blob/master/chocolate%20wrapping%201.png)

# component hierarchy

![](https://github.com/a-division-2019-20-odd/Repo-11/blob/master/DOC1.png)



## system interaction details ( for above sub system )
1.material interaction
2.energy interaction
3.data interaction
4.spatial

## 1.starting the system 

|interaction|sub system 2|sub system 3|sub system 4|
|----|----|----|----|
|energy interaction|yes|yes|yes|
|data interaction|yes|no|no|
|material interaction|no|no|no|
|special interaction|yes|no|no|

**justification**

1-energy flow will takes from sub system 1 to all the remaining sub systems

2-data interaction to continue the process will takes from sub system 1 to sub system 2

3- there is no material interaction from sub system 1 to remaining sub systems  


## 2.storing and processing unit

|interaction|sub system 1|sub system 3|sub system 4|
|----|----|----|----|
|energy interaction|yes|no|no|
|data interaction|yes|yes|yes|
|material interaction|no|yes|no|
|spatial interaction|yes|yes|no|

**justification**
1-energy interaction takes between sub system 1 and sub system 2

2-datat interaction takes from sub system 2 to remaining sub systems that to continue the process

3-chocolate and wrapping foil flow is there between sub system 2 and sub system 3




## 3.chocolate wrapping unit

|interaction| sub system 1|sub system 2|sub system 4|
|----|----|----|----|
|energy interaction|yes|no|no|
|data interaction|yes|yes|yes|
|material interaction|no|yes|yes|
|spatial interaction|no|yes|yes|

**justification**

1-energy is taken from sub system 1

2-there is datat interaction between all the sub systems to continue the process

3-sub system 3 receives chocolate and foil from sub system 2 and gives out the wrapped chocolate to sub system 4 

## 4.process complection unit
 
|interaction|sub system 1|sub system 2|sub system 3|
|----|----|----|----|
|energy interaction|yes|no|no|
|data interaction| no|no|yes|
|material interaction|no|no|yes|
|spactial interaction|no|no|yes|

**justification**

1-receives energy from sub system 1

2-takes data to complete the process from sub system 3

3-receives the wrapped chocolate from sub system 3




