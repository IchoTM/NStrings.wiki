# The Format Family of Functions!

Functions within the format family are designed to modify data within set parameters. 

There is currently one function within the format family:

| name |
|------|
| `autoForm()` |


***

## `autoForm()` 

`autoForm()`, standing for automatic format, is useful to make any string follow general legality that is used in things like filenames. It removes all  characters that are marked in the private vector `illegalChars` and replaces spaces with underscores.

> ! YOU MUST SET ILLEGALCHARS IN ORDER FOR AUTOFORM TO CHANGE ANYTHING OUT SIDE OF SPACES ! see [legal family](https://github.com/IchoTM/ExpandedStrings_for_CPP/wiki/The-Legal-Family)

The syntax is:
```c++
nstringObj.autoForm();
```

_autoForm() takes no parameters._

### Example: 
```c++
#include "nstring.h"
#include <iostream>

/*The output of the code below:
* example_File_Name.txt                           
*/

using namesapce std;

int main()
{
   nstring myStr
   myStr.append("example File Name!!!");
   
   myStr.autoForm();
   myStr.append(".txt")

   std::cout << myStr << std::endl;
   return 0;
}
```