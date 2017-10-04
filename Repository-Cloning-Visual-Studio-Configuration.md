# Source Control
Everything required for the project to run on your computer is included in the GitHub repository.
* Source Code
* Solution Files
* OpenCV Library (LIBs + DLLs)
* Sample/Test Images/Video

To clone the project, I use SourceTree GUI (also what I used at work). You can also use:
* Visual Studio Team Explorer (Git integration plugin)
* GitHub Desktop Client
* Just download a ZIP from the webpage (BAD idea!)
* Your favorite source control software

# Visual Studio
Following are some miscellaneous details relating to the configuration of Visual Studio with libraries/DLLs (mainly for OpenCV, applicable to other libraries as well).

## Things to configure in VS
* OpenCV include/library relative paths
* dll storage and post build copy to execution folder.
* ImageWatch plugin to view CV::Mat

## Configuration Steps/Paths
**Include Files**
* C/C++ -> General -> Additional Include Directories: $(ProjectDir)..\..\opencv\include
* VC++ Directories -> Include Directories: $(ProjectDir)..\..\opencv\include

**Libraries**
* -> Library Directories: $(ProjectDir)..\..\opencv\x64\vc14\lib
* Linker -> General -> Additional Library Directories: $(ProjectDir)..\..\opencv\x64\vc14\lib;
* -> Input -> Additional Dependencies: opencv_core330d.lib; opencv_highgui330d.lib;opencv_imgcodecs330d.lib; opencv_imgproc330d.lib; opencv_objdetect330d.lib; opencv_features2d330d.lib; opencv_videoio330d.lib