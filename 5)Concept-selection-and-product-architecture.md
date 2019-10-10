**Identified and prioritised objectives:**
1. Safety
1. Ease of use
1. Portability
1. Use of standard parts
1. Cost




**Assigned weightages for stated objectives:**

|**OBJECTIVES**|**WEIGHTAGE**|
|--|--|
|Safety |9|
|Ease of use|7|
|Portability|5|
|Use of standard parts|3|
|Cost|2|

**PUGH CHART**

|**OBJECTIVES**|**DESIGN IDEA 1**|**DESIGN IDEA 2**|**DESIGN IDEA 3**|**DESIGN IDEA 4**|
|--|--|--|--|--|
|Safety(9)| Datum |  ++  | +   |   +  |
|Ease of use(7) |Datum  | -   |  ++  |   +  |
|Portability(5)|Datum  | ++   |  +  |  -- |
|Use of standard parts(3)|Datum  | ++   |  --  | - |
|Cost(2)| 00 |  +  |   -- | - |
|+SCORE| - |36(+) |  28(+)  |  16(+)   |
|-SCORE|- | 7(-)  |  10(-)   |  15(-)  |
|TOTAL| 00  | 29   |   18  |   1  |




**JUSTIFICATIONS**

**DESIGN 1**

|**OBJECTIVES**|**SCORE GIVEN**|**JUSTIFICATION**|
|--|--|--|
|safety |  |DATUM|
|Ease of use|  |DATUM|
|Portability  |  |DATUM|
|Use of standard parts|  |DATUM|
|Cost|  |DATUM|

**DESIGN 2**

|**OBJECTIVES**|**SCORE GIVEN**|**JUSTIFICATION**|
|--|--|--|
|Safety|   | Loading and unloading is safer in this design as the goods are held safely by load holder and there are no sharp edges   |
|Ease of use|   | work done is automatically ,using aurdino and motors   |
|Portability|    |  Can be Moved from one place to another with the help of chessi connected with motors  |
|Use of standard parts|   | Most of the parts are commonly used in mechanisms   |
|Cost|    |  Maintenance cost is  not so high when compared to the other designs
 |

**DESIGN 3**

|**OBJECTIVES**|**SCORE GIVEN**|**JUSTIFICATION**|
|--|--|--|
|Safety|   |  Loading and unloading is not safer as it contains sharp edge and might harm  |
|Ease of use|   | It is a semiautomatic machine which requires labourers to get the work completed  |
|Portability|    |  It can move from one place to another   |
|Use of standard parts|   | Most of the parts are not commonly used in mechanism   |
|Cost|    |  Maintenance cost is high when compared to other designs |

**DESIGN 4**

|**OBJECTIVES**|**SCORE GIVEN**|**JUSTIFICATION**|
|--|--|--|
|safety|   | loading and unloading is not safer as it contain sharp edges  |
|Ease of use|   |  work done is manually and their is requirement of labourers   |
|Portability|    | It cannot be moved from one place to other    |
|Use of standard parts|   |  Most of the parts are commonly used in mechanism  |
|Cost|    | Maintenance cost is bit high   |

**PRODUCT ARCHITECTURE**

 ### Selected design: Design 2

![2](https://github.com/e-division-2019-2020-odd/Repo-02/blob/master/design%202.jpg?raw=true)

**CLUSTERING OF SUBSYSTEM**

![1](https://github.com/e-division-2019-2020-odd/Repo-02/blob/master/c%20of%20fun.PNG?raw=true)



### Identified list of subsystems:

1.Input unit. 

2.Loading unit. 

3.Unloading unit. 

4.Acknowledgement. 


### Component Hierarchy:

![c](https://github.com/e-division-2019-2020-odd/Repo-02/blob/master/component%20hirearchy.jpg?raw=true)

    






### System Interaction details table:

### 1.User input system:

|INPUT|LOADING AND UNLOADING SYSTEM|NOTIFICATION SYSTEM|
|--|--|--|
|Material|1|0|
|Data|0|0|
|Energy|1|1|
### Justification:
1.Material to load is given by user input system to loading and unloading system and no material is going to notification system.

2.No data is transferred to both the system.

3.Energy is required for both the subsystems.

### 2.Loading and Unloading system:

|INPUT|USER INPUT SYSTEM|NOTIFICATION SYSTEM|
|--|--|--|
|Material|0|0|
|Data|0|1|
|Energy|0|1|
### Justification:
1.No material is going to both the subsytems.

2.No data is given to user input subsytem whereas data is transferred to notification system i.e., information is sent.

3.No energy is sent to user input subsytem whereas notification subsystem needs energy indication.

### 3.Notification system:

|INPUT|USER INPUT SYSTEM|LOADING AND UNLOADING SYSTEM|
|--|--|--|
|Material|0|1|
|Data|1|0|
|Energy|0|1|
### Justification:
1.No material is going to user input system whereas after loading material is transferred is going to loading and unloading subsystem.

2.Data is transferred from notification to user input subsystem but not to loading and unloading system.

3.No energy is transferred from notification subsystem to user input subsystem  whereas energy is required to notify after loading and unloading is done.
 










