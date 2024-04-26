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
***

# `addLaw()` 


`addLaw()` adds the specified character to `illegalChars`.

The syntax is:
```c++
expStrObj.addLaw(char outlaw);
```
|VarName|Use|
|-------|---|
| outlaw | character to be added to illegalChars |

### Example: 
```c++
#include "expStr.h"
#include <iostream>

using namesapce std;

/* output:
 * xampl
 */

int main()
{
   expStr myStr
   myStr.append("example");
   
   myStr.addLaw('e');
   myStr.autoForm(); //see autoForm() in Format Familly
   cout << myStr;

   return 0;
}
```

***
> Oh nyo, the west of this awticle is undew constwuction. Come back later 😸 !
