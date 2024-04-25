# The Sheer Family of Functions!

# `sheer()`

`sheer();` removes designated characters from a string and adds them to another.

The syntax is:
```c++

expStrObj.sheer(string s, int star, int amt);

```

|VarName|Use|
|-------|---|
| s | the string receiving the sheered data |
| star | int value indicate the index that the `sheer();` method should start at |
| amt | int value representing how many characters from the starting position should be sheered |

### Example: 
```c++
#include "expStr.h"
#include <iostream>

/*output of the code below:
* hello
* 987489
*/

using namesapce std;

int main()
{
   expStr myStr;
   expStr save;
   
   myStr.append("98749hello");
   myStr.sheer(save, 0, 5);
   
   std::cout << myStr << std::endl;
   std::cout << save << std::endl;
   return 0;
}
```
