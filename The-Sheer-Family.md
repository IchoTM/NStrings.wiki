# The Sheer Family of Functions!

Functions within the sheer family are designed to move data from one nstring object to another. The conditions on what is moved depends on the function as they each have their own utility to offer.

There are currently two functions within the sheer family:
| name |
|------|
| `sheer()` |
| `sheerUntilMarker()` |

***

## `sheer()`

`sheer();` removes designated characters from a string and adds them to another.

The syntax is:
```c++

nstringObj.sheer(string s, int star, int amt);

```

|VarName|Use|
|-------|---|
| s | the string receiving the sheered data |
| star | int value indicate the index that the `sheer();` method should start at |
| amt | int value representing how many characters from the starting position should be sheered |

### Example: 
```c++
#include "nstring.h"
#include <iostream>

/*output of the code below:
* hello
* 987489
*/

using namesapce std;

int main()
{
   nstring myStr;
   nstring save;
   
   myStr.append("98749hello");
   myStr.sheer(save, 0, 5);
   
   std::cout << myStr << std::endl;
   std::cout << save << std::endl;
   return 0;
}
```

***

## `sheerUntilMarker()`

`sheerUntilMarker();` removes designated characters from a string and adds them to another using a marking character to indicate when the sheering should stop.

The syntax is:
```c++

nstringObj.sheerUntilMarker(string s, char m, int star, bool remMar);

```

|VarName|Use|
|-------|---|
| s | the string receiving the sheered data |
| m | character meant to mark where the function should stop |
| star | int value indicate the index that the `sheer();` method should start at |
| remMar | bool value indicating if the marking character should be deleted after the sheer|

### Example: 
```c++
#include "nstring.h"
#include <iostream>

/*The output of the code below:
* hello
* 98749                           
*/

using namesapce std;

int main()
{
   nstring myStr;
   nstring save;
   
   myStr.append("98749_hello");
   myStr.sheerUntilMarker(save, '_', 0, true);
   
   std::cout << myStr << std::endl;
   std::cout << save << std::endl;
   return 0;
}
```