# Overview

This document helps you install RenderToolbox4 and the Computational Image Systems Engineering toolbox (CISET) on a Mac OS and Linux system. These two toolboxes are being co-developed, though both can be useful on their own.

The installation consists of 5 steps. Make sure you are following the instructions of your operating system. At the end of document, we show several issues that you may encounter in the process of installation. Feel free to refer them when you have troubles!

## Step 1.  Download repositories from github (For both MacOS and Linux) 
As a preparation for both system, you will want to install a set of closely related toolboxes to make the most out of CISET. First create a local directory in terminal (i.e git_repo in this example) and type the following commands under that directory to download the toolboxs:

    git clone https://github.com/scienstanford/ciset.git
    git clone https://github.com/scienstanford/RenderToolbox4.git
    git clone https://github.com/RenderToolbox/mexximp.git
    git clone https://github.com/RenderToolbox/mPbrt
    git clone https://github.com/imageval/iset.git

We suggest that after you clone the directories you arrange them in this nested way.  This arrangement makes it easier to set your Matlab path
![file_arrangement](https://github.com/RenderToolbox/RenderToolbox4/wiki/images/file_arrangement.png)

This is only a suggestion, and you can reorganize them.  Make sure all the directories are on your Matlab path.

## Step 2. Install assimp and openexr in terminal 
### 2.1 MacOS Version  

In MacOS system, we use brew command to install assimp and openexr. If you do not yet have Homebrew installed, we suggest you [get it](https://brew.sh/). This is the command used to install Homebrew on MacOS

    /usr/bin/ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)";

If you already installed Homebrew on your computer, we still recommend you to check the version of your brew and update it if it's an old version since an old version of Homebrew may let you download old versions of assimp and openexr. RenderToolBox4 may not be compatible to very old versions of them. To check the version of Homebrew:

    brew list --versions git

To update your Homebrew:

    brew update

Then use the following commands to install assimp and openexr: 

    brew install assimp
    brew install openexr

### 2.2 Linux Version

We have installed on our Ubuntu Linux platform. We use the apt-get package manager to install **libopenexr**:
     
    sudo apt-get install libopenexr-dev openexr

You may also need to install **zlib**:

    sudo apt-get install zlib1g-dev

To install assimp, first you need to download the source code using:

    git clone https://github.com/assimp/assimp.git

Go to the source folder ( cd assimp/) and type the following command:

    cmake CMakeLists.txt -G 'Unix Makefiles'
    make

Finally, when you use ['assimp' on Linux](https://github.com/RenderToolbox/mexximp#note-on-linux-library-version-hell) there can be issues about finding the library.  Locally at Stanford, we had added this line to our login files (.bashrc)

    export LD_PRELOAD=/usr/lib/x86_64-linux-gnu/libstdc++.so.6

## Step 3. Installing Docker (For both MacOs and Linux) 

Download and install the community edition of [Docker](https://www.docker.com/).  The docker default memory allocation is small (2 GB and 2 CPUs).  You might want to adjust it to 6 or 8 GB and 3 or 4 CPUs in the preferences page under "Advanced".

 ![Docker_setting_page](https://github.com/RenderToolbox/RenderToolbox4/wiki/images/Docker_setting_page.png)

At the Stanford site, we also need to make sure that users are in the 'docker group'.  See your system admin if you receive an error saying that you do not have permission to run docker!

## Step 4. Few more steps to set RenderToolbox4 in Matlab (For both Matlab and Linux)

There is a complete installation instructions to set up RenderToolbox4 here [on this site](https://github.com/RenderToolbox/RenderToolbox4).  We have a shortened and simplified version here. (Add toolboxtoolbox notes at some point.) Open Matlab and go to the directory where you downloaded all the resources in Step 1. 

First, make sure you can compile mex files on your system. On the MacOS, most people install Xcode from the Apple Developers Edition. To confirm that your mex compiler works. 

    mex -setup 

(We had trouble with Matlab 2016a and Xcode, but later versions seem to be OK.)  A satisfactory return on the Mac is
```
MEX configured to use 'Xcode with Clang' for C language compilation.
Warning: The MATLAB C and Fortran API has changed to support MATLAB
	 variables with more than 2^32-1 elements. You will be required
	 to update your code to utilize the new API.
	 You can find more information about this at:
	 http://www.mathworks.com/help/matlab/matlab_external/upgrading-mex-files-to-use-64-bit-api.html.

To choose a different language, select one from the following:
 mex -setup C++ 
 mex -setup FORTRAN
```
The situation is a little different on Linux, where mostly people use `gcc`.

Second, change into the mexximp directory (RenderToolbox4/mexximp/makeMexximp.m) and run

    makeMexximp

You may get some warnings, but we think that's OK.

Third, change into the directory (RenderToolbox4/Utilities/ReadMultispectralEXR/ReadMultichannelEXR/) and run 

     rtbMakeReadMultichannelEXR

Fourth, configure RenderToolbox4 preferences by using the template provided in the root directory of RenderToolBox 4. For many people, you can initialize by simply running

     rtbLocalConfigTemplate.m

If you wish to customize, then copy rtbLocalConfigTemplate.m to rtbLocalConfig.m and run the modified version. his program, and it will set your RenderToolbox4 preferences in your Matlab environment.

Defaults you might want to change are

 * image size parameters

## Step 5. Run a test script

You are now ready to see if the whole package is functioning.  Try running

    rtbMakeChessSet

When the program finishes, you should see a image as below:

![Front Page](https://github.com/RenderToolbox/RenderToolbox4/wiki/images/rtbMakeChessSet.png)

# Possible issues

## Mac OS brew issues

The brew install had some version issues that caused Wandell trouble. The build required ilmbase version that was not installed.  He tried brew uninstall ilmbase, brew upgrade, and then

     brew upgrade
     brew uninstall openexr
     brew uninstall ilmbase
     brew install openexr

Further brew issue was that `brew install assimp` did not create the necessary symbolic links.  So, Wandell had to run `brew link assimp`




