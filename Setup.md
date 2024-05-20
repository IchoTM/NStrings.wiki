# How to setup NStrings using Visual Studio
![image](https://github.com/IchoTM/ExpandedStrings_for_CPP/assets/103674864/7c7015ce-3e08-4877-b797-4c8d51758972)

This set up tutorial is specifically for Visual Studio. if you are using a Different IDE search "How to consume a static library in [Your IDE Here]"

There are two methods to adding NStrings to your project, if one doesn't work try the other, if they both don't work make a issue and I can assist😸 

## Method 1: Adding the .lib as a file in the solution
### Step 1: Download the latest release of Nstrings
You _can_ download older versions if you'd like but this walkthrough is meant for setting up v0.1.0-Beta and onward

### Step 2: Unzip and organize
Unzip the release package downloaded from step one. While the place you save it doesn't particularly matter it is recommend that its folder is in the same directory as your project folder.

![image](https://github.com/IchoTM/ExpandedStrings_for_CPP/assets/103674864/4e871351-d454-4bad-aece-bc21f1452bf5)

(In the image both directories are in `..\Desktop\Demo`)
### Step 3: Open your project
Or start a new one. The process is the same either way.

### Step 4: Add "NString_Static.lib" to the project
To do this right click the top node of your project in your solution explorer and under "Add" click "Existing Item" (Shown Below)
![image](https://github.com/IchoTM/ExpandedStrings_for_CPP/assets/103674864/4b0d7378-1299-47c1-9f21-fbf2100577a4)
 
Then in the file window navigate to the directory that contains `NString_Static.lib` and click "Add"
![image](https://github.com/IchoTM/ExpandedStrings_for_CPP/assets/103674864/6a251b9a-e91c-45e3-9151-ff3f3cdb3cef)

### Step 5: Include NString.h
This step will vary depending on how you set up your directories but using the setup shown in step 2 the line to include the .h file will be
```
#include "..\NStrings\nstring.h"
```
## Method 2: Adding NStrings as an additional dependency
> 🚧 Work in Progress 🚧  
***
Now you can use nstrings in your project! 😸 