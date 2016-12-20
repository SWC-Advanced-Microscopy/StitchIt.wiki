This page describes the process of using Git to clone the *StitchIt* repository and then installing in MATLAB.

## Cloning the repository
The first thing you need to do is get *StitchIt*'s code onto you machine. On the project's [main page](https://github.com/BaselLaserMouse/StitchIt) is a green button near the top right of the screen that says "Clone or download". From here you can download a zip file containing *StitchIt* or, much better, clone *StitchIt* using Git. If you plan on seriously using *StitchIt* you should **definitely** clone it with Git. *StitchIt* receives regular updates and Git makes it easy to keep track of these and stay up to date. To clone and stay up to date with Git do the following:

- Download and install free Git client such as [http://www.syntevo.com/smartgit/](SmartGit) or [GitKrakken](https://www.gitkraken.com/). 
- Clone the repository using the URL you see when you press the green "Clone or download" button. [SmartGit instructions](http://crunchify.com/smartgit-setup-guide-my-favorite-client-for-git-and-mercurial/) [GitKrakken instructions](https://support.gitkraken.com/getting-started/guide). 
- Once cloned, both of these tools have a "pull" button that checks for updates on GitHub and downloads them if available. 
- If all you're doing is *cloning* the repository and staying up to date with *pull* then that's all you need to do. If you would like to learn more about Git, possibly to contribute to *StitchIt*, then the [Atlassian Git tutorial](https://www.atlassian.com/git/tutorials/what-is-version-control) is a great starting point. 


## Installing in MATLAB
You should now have a directory somewhere on your computer that contains *StitchIt*. 
The easiest way of installing *StitchIt* in MATLAB is to add it to [the MATLAB path](https://www.mathworks.com/help/matlab/matlab_env/what-is-the-matlab-search-path.html) using the [pathtool](https://www.mathworks.com/help/matlab/ref/pathtool.html?searchHighlight=pathtool&s_tid=doc_srchtitle) command:
- Start MATLAB.
- Run `pathtool` and a GUI will open.
- Click "Add with subfolders".
- Navigate to the *StitchIt* directory. Enter it and select the `code` directory then press "Open".
- The `code` directory and all it's subdirectories are now added to the "MATLAB search path" list. 
- Hit "Save". This will update a file called `pathdef.m` that contains the list of directories you see in the GUI.

A common problem is that MATLAB complains you don't have write access to save the `pathdef.m` file. 
This happens because by default you are editing and then attempting to save the `pathdef.m` file in the MATLAB install directory. 
A solution to this problem is [outlined here](https://www.mathworks.com/matlabcentral/answers/101765-why-am-i-unable-to-save-my-matlab-path-using-matlab-7-9-r2009b). 
Basically, the answer is to to tell the GUI to save the file in your [startup folder](https://www.mathworks.com/help/matlab/matlab_env/matlab-startup-folder.html). 
Typing `userpath` will report which the startup folder is. You save the `pathdef.m` file in there. 

Note that an alternative approach is to create a file called `startup.m` in your startup folder. 
This file will be run every time MATLAB starts. 
In the `startup.m` file you can use the [genpath](https://www.mathworks.com/help/matlab/ref/genpath.html) and [addpath](https://www.mathworks.com/help/matlab/ref/addpath.html) commands to add directories to the path. 
Doing this has the **advantage** that if a future release of *StitchIt* has a different path (i.e. a directory is added or removed) then this will be automatically dealt with when `startup.m` runs. 

## Installing dependencies

In the same manner as for *StitchIt*, clone and add to your path [YAML MATLAB](https://github.com/raacampbell/yamlmatlab) and, optionally, [Slack MATLAB](http://www.mathworks.com/matlabcentral/fileexchange/48508-slackmatlab) if you wish to send Slack progress messages during data acquisition. 
Note that neither of these projects has a `code` directory. 
In the `pathtool` GUI just add the single project directory and don't add subfolders. 
If you add subfolders MATLAB will add the hidden `.git` directory and all its many subfolders.    

## Problems?
*StitchIt* should have no other dependencies. 
If you get an error that indicates a function is missing, please [file a bug report](https://github.com/BaselLaserMouse/StitchIt/issues).