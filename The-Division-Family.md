# The Division Family of Functions!

The functions classically return vectors that contain the data of the original string divided in some fashion

There are currently one function within the division family:
| name |
|------|
| `divideByDelim()` |

***

## `divideByDelim()`

`divideByDelim();` breaks a string into separate parts based on a provided delimitator. It also can erase the data of the base string if that is deemed as necessary. 

The syntax is:
```c++

nstringObj.divideByDelim(char delim, bool clear);

```

|VarName|Use|
|-------|---|
| delim | The delimitator to divide by |
| clear | Dictates if the base string should be erased or not |


### Example: 
```c++
#include "nstring.h"
#include <iostream>

/*The output of the code below:
* 280 039 459
* 280.039.459                
*/

using namesapce std;

int main()
{
    nstring test;
    vector<nstring> divd;
    test = "280.039.459";
    divd = test.divideByDelim('.',false);
    cout << divd[0] << ' ' << divd[1] << ' ' << divd[2] << endl;
    cout << test;
}
```