# The `sheer();` Function

`sheer();` removes designated characters from a string and adds them to another.

The syntax is:
```c++

advStrObj.sheer(string t, string s, int star, int amt);

```

|VarName|Use|
|-------|---|
| t | the base string that is being sheered from |
| s | the string receiving the sheered data |
| star | int value indicate the index that the `sheer();` method should start at |
| amt | int value representing how many characters from the starting position should be sheered |


### Example: 
```c++
#include "expStr.h"
#include <iostream>

using namesapce std;

int main()
{
   expStr myStr;
   expStr save;
   
   myStr.append("98749hello");
   myStr.sheer(myStr, save, 0, 5);
   
   std::cout << myStr << std::endl;
   std::cout << save << std::endl;
   return 0;
}
```
output:
```
hello
98749
```