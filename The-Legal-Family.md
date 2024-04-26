# The Legal Family of Functions!

Functions within the legal family are designed to set the rules used by the format family. Laws are individual to each expStr instance and need to be set for each instance as the default value for illegalChars is empty.

There is currently four functions within the legal family:

| name |
|------|
| `baseLaw()` |
| `addLaw()` |
| `rmvLaw()` |
| `getLaws()` |

***

# `baseLaw()` 


`baseLaw()` populates sets illegalChars to very common characters that are illegal to have in things like file names.

| Character |
|-----------|
| # |
| % |
| & |
| { |
| } |
| \ |
| < |
| > |
| * |
| ? |
| / | 
| $ |
| ! |
| ' | 
| " |
| : |
| @ |
| + |
| ` | 
| pipe (can't type it with markdown) |
| = |

The syntax is:
```c++
expStrObj.baseLaw();
```

_baseLaw() takes no parameters._

### Example: 
```c++
#include "expStr.h"
#include <iostream>

using namesapce std;

int main()
{
   expStr myStr
   myStr.append("example");
   
   myStr.baseLaw();

   return 0;
}
```