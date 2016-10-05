# ViSP for Romeo

This page summarize the procedure to crosscompile ViSP for the robot Romeo from SoftBank Robotics Europe on a linux machine

# Prerequisites: 

* Installing ViSP and its dependencies:
       http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-install-ubuntu.html

* Required softwares:
       Depending on the robot the version of the crosstoolchain might change.
       `ctc-linux64-atom-2.3.1.23`


# Modifying the ViSP directory for Cross-Compiling

Only one file needs to be modified: `CMakeLists.txt`

_Suggestion: Add comments before and after the modification with a title, to quickly be able to enable or disable the change if ViSP needs to be recompiled with or without the crosstoolchain._


1. Add the following block below the line `vp_clear_vars(VISPModules_TARGETS)`:

   `#---------------------- ROMEO ADDITIONS FOR CROSS COMPILING -------------------------`

   `set(NAOCROSS ${_ROOT_DIR})`

   `set(ENV{ZLIB_DIR} "${NAOCROSS}/zlib")`

   `set(ENV{LIBJPEG_DIR} "${NAOCROSS}/jpeg")`

   `set(ENV{LIBPNG_DIR} "${NAOCROSS}/png")`

   `set(ENV{OpenCV_ROOT_DIR} "${NAOCROSS}/libnaoqi")`

   `set(ENV{ZBAR_DIR} "${NAOCROSS}/zbar")`

   `set(ENV{LIBUSB_1_HOME} "${NAOCROSS}/usb_1")`

   `set(ENV{FFMPEG_DIR} "${NAOCROSS}/ffmpeg")`

   `set(ENV{BZIP2_DIR} "${NAOCROSS}/bzip2")`

   `#--------------------------------------------------------------------------------------`
2. Replace the line:
   `VP_OPTION(USE_OPENCV "OpenCV;MyOpenCV" QUIET "Include OpenCV support" "OpenCV_DIR;OpenCV_FOUND;OPENCV_FOUND" ON)` 
   With the following line:
   `VP_OPTION(USE_OPENCV OpenCV2 QUIET "Include OpenCV support" "OpenCV_DIR;OpenCV_FOUND;OPENCV_FOUND" ON)`

3. Turn option X11 `OFF` on the line `VP_OPTION(USE_X11 X11 "" "Include X11 support" "" ON)`


# Cross-Compiling ViSP

* In a terminal, launch `cmake-gui`
* On the field "Where is the source code?" add "/path_to_ViSP_directory/visp"
* On the next field "Where to build the binaries?" add "/path_to_ViSP/visp/build-atom2.3"
  _atom2.3 is the name of the crosstoolchain used for cross-compiling_
* Hit the configure button. 
* Answer yes to "Would you want to create this folder?" question.
* Select the 3rd choice: "Specify toolchain file for cross-compiling" 
* Navigate to the `ctc-linux64-atom-2.3.1.23` folder and select the `toolchain-atom.cmake`
* End selection
* Hit the configure button a second time
* Hit the generate button and leave cmake-gui
* In the terminal, go to your build directory `cd /path_to_visp/visp/build-atom2.3` and do a `make -j8` (or more if your computer allows it)

# Setting the libraries in the robot

* Copy all the visp libraries contained in the folder "build-atom2.3/lib" into the robot. As you'll need to be root on the robot, you will first copy the libraries on the home of Romeo `scp libvisp_* nao@198.18.0.1:/home/nao`
* Log into the robot `ssh nao@198.18.0.1` and make yourself root `su -` password on Romeo robot is "root"
* Copy the visp libraries into /usr/lib `mv libvisp_* /usr/lib`
* Restart naoqi `./restart_all_naoqi.sh`

Visp libraries are now running on Romeo.

# Testing visp on Romeo with the example "poseEstimationFromPoints"

1. Get the example code here:
   http://visp-doc.inria.fr/doxygen/visp-daily/tutorial-pose-estimation.html
2. You'll get the following files:
   * CMakeLists.txt
   * square.pgm
   * tutorial-homography-from-points.cpp
   * tutorial-pose-from-points-image.cpp
   * tutorial-pose-from-points-tracking.cpp
3. In the file `tutorial-pose-from-points-image.cpp`:
   * Comment out the following lines:
   
   `#if defined(VISP_HAVE_X11)`
   
   `    vpDisplayX d(I);`
   
   `#elif defined(VISP_HAVE_GDI)`
   
   `    vpDisplayGDI d(I);`
   
   `#elif defined(VISP_HAVE_OPENCV)`
   
   `    vpDisplayOpenCV d(I);`
   
   `#endif`

   
   `vpDisplay::display(I);`

   `vpDisplay::displayFrame(I, cMo, cam, 0.05, vpColor::none);`

   `vpDisplay::flush(I);`

   `if (vpDisplay::getClick(I, false)) break;`

   _Basically every vpDisplay lines, since there is no graphical possibility inside the robot_

   * To see the results plot in the log of the robot:
       - Add `#include <alcommon/almodule.h>` at the beginning of the file
       - Bellow the line computePose(point, dot, cam, init, cMo); write qiLogInfo("cMo: ") << cMo;
   