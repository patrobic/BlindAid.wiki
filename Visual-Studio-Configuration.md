
# Visual Studio
Following are some miscellaneous details relating to the configuration of Visual Studio with libraries/DLLs (mainly for OpenCV, applicable to other libraries as well).

## Things to configure in VS
* OpenCV include/library relative paths
* dll storage and post build copy to execution folder.
* ImageWatch plugin to view CV::Mat

## Configuration Steps/Paths
**Include Files**

    C/C++ -> General -> Additional Include Directories: $(ProjectDir)..\..\opencv\include
    VC++ Directories -> Include Directories: $(ProjectDir)..\..\opencv\include

**Libraries**

    -> Library Directories: $(ProjectDir)..\..\opencv\x64\vc14\lib
    Linker -> General -> Additional Library Directories: $(ProjectDir)..\..\opencv\x64\vc14\lib;
    -> Input -> Additional Dependencies: opencv_core330d.lib; opencv_highgui330d.lib;opencv_imgcodecs330d.lib; opencv_imgproc330d.lib; opencv_objdetect330d.lib; opencv_features2d330d.lib; opencv_videoio330d.lib
