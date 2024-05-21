# How to setup NStrings using Visual Studio
![image](https://github.com/IchoTM/ExpandedStrings_for_CPP/assets/103674864/7c7015ce-3e08-4877-b797-4c8d51758972)

This set up tutorial is specifically for Visual Studio. if you are using a Different IDE search "How to consume a static library in [Your IDE Here]"

There are two methods to adding NStrings to your project, if one doesn't work try the other, if they both don't work make a issue and I can assist😸 

Pros and Cons of each method

| Method # | Pro | Con |
|----------|-----|-----|
| Method 1 | Faster and more concise | Requires manual upgrading |
| Method 2 | Will automatically update if you replace the .h and .lib while keeping names and locations the same | Can be seen as confusing or harder to do |

## Method 1: Adding the .lib as a file in the solution
### Step 1: Download the latest release of Nstrings
~~You _can_ download older versions if you'd like but this walkthrough is meant for setting up v0.1.0-Beta and onward~~ _All versions older than v0.1.0-beta have been deprecated as of 24/5/24_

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
### Step 1: Download the latest release of Nstrings
~~You _can_ download older versions if you'd like but this walkthrough is meant for setting up v0.1.0-Beta and onward~~ _All versions older than v0.1.0-beta have been deprecated as of 24/5/24_

### Step 2: Unzip and organize
Unzip the release package downloaded from step one. While the place you save it doesn't particularly matter it is recommend that its folder is in the same directory as your project folder.

![image](https://github.com/IchoTM/ExpandedStrings_for_CPP/assets/103674864/4e871351-d454-4bad-aece-bc21f1452bf5)

(In the image both directories are in `..\Desktop\Demo`)
While this is not all that necessary for this method of installation it still makes it helpful

### Step 3: Open your project
Or start a new one. The process is the same either way.

### Step 4: Open your project properties
You can do this by hitting Alt+Enter or right clicking on the top node of your solution and clicking properties. 

![image](https://github.com/IchoTM/NStrings/assets/103674864/bdb94513-bfd6-4fad-809e-4e436dc6248b)

### Step 5: Navigate to "Additional Dependencies"
To do this go to the "Linker" tab on the left side menu and select "Input"

![image](https://github.com/IchoTM/NStrings/assets/103674864/f5f98e38-bd41-448e-a983-f0d2afc2140c)

### Step 6: Add `NString_Static.lib` to "Additional Dependencies"
In the large box on the right locate the line named "Additional Dependencies" which should be at the top and look like the attached image

![image](https://github.com/IchoTM/NStrings/assets/103674864/06372429-46fb-4842-a16e-367fbd5cd3aa)

At the front of the list in the right most field add the file path to `NString_Static.lib` followed by a semi-colon
> This Step will vary depending on where you save NStrings, the file path in the image would work given the example in step 2

![image](https://github.com/IchoTM/NStrings/assets/103674864/74b9c0e8-8838-478a-a8e6-99cd61f8c6c8)

### Step 7: Include NString.h
This step will vary depending on how you set up your directories but using the setup shown in step 2 the line to include the .h file will be
```
#include "..\NStrings\nstring.h"
```
***
Now you can use nstrings in your project! 😸 