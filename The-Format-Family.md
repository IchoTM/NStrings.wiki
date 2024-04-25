# The Format Family of Functions!

Functions within the format family are designed to modify data within set parameters. 

There is currently one function within the format family:

| name |
|------|
| `autoForm()` |


***

# `autoForm();` 

`autoForm()`, standing for automatic format, is useful to make any string follow general legality that is used in things like filenames. It removes all special characters completely and replaces spaces with underscores.

The syntax is:
```c++
expStrObj.autoForm();
```

_autoForm() takes no parameters._

### Example: 
```c++
#include "expStr.h"
#include <iostream>

/*The output of the code below:
* example_File_Name.txt                           
*/

using namesapce std;

int main()
{
   expStr myStr
   myStr.append("example File Name!!!");
   
   myStr.autoForm();
   myStr.append(".txt")

   std::cout << myStr << std::endl;
   return 0;
}
```