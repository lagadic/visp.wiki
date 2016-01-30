# Overview

This document is intended to software developers who want to migrate their code from ViSP 2.x to ViSP 3.0.0.

ViSP 3.0.0 introduced a new modular software architecture where ViSP capabilities are grouped in several modules (_core_, _io_, _gui_, _vision_…). As a result, the user will find several shared or static libraries, one for each module (_libvisp_core_, _libvisp_io_, _libvisp_gui_, _libvisp_vision_…) compared to ViSP 2.x where all algorithms were grouped in the same library (_libvisp_).

Next we describe most notable changes and provide details and examples of transition actions.

## ViSP repository migrates to GitHub

Source code migrates from InriaForge http://gforge.inria.fr/projects/visp/ to GitHub https://github.com/lagadic/visp.

## ViSP contrib repository

We initiate _visp_contrib_ a GitHub repository https://github.com/lagadic/visp_contrib intended for development of “extra” modules that are contribution from the community, or that do not have stable API, that are not well-tested or that cannot be added to ViSP due to licensing. The scheme adopted in _visp_contrib_ could be replicated by users who want to develop additional modules based on ViSP. 

You can build ViSP, so it will include the modules from _visp_contrib_ repository. Here is the CMake command:

    $ cd <parent_dir>
    $ git clone https://github.com/lagadic/visp.git
    $ git clone https://github.com/lagadic/visp_contrib.git
    $ mkdir visp-build
    $ cd visp-build
    $ cmake -DVISP_CONTRIB_MODULES_PATH=../visp_contrib/modules ../visp
    $ make -j4


## Headers layout

In 2.x all headers were located in _visp_ subfolder (_visp/vpMatrix.h_). 

In 3.0.0 all the headers corresponding to a given module are located in _visp3_ folder (_visp3/core/vpMatrix.h_). For compatibility reasons, these headers are also available in _visp_ folder (_visp/vpMatrix.h_) as for the previous release.

The following sample code builds with ViSP 2.x as well with 3.0.0 without any changes:

```
#include <visp/vpColVector.h>
#include <visp/vpHomogeneousMatrix.h>
#include <visp/vpDot2.h>
#include <visp/vpMbEdgeTracker.h>

int main()
{
  vpColVector v(6);
  vpHomogeneousMatrix cMo;
  vpDot2 blob;
  vpMbEdgeTracker mbt;
}
```
Now it is possible to modify the headers to better identify ViSP 3.0.0 modules they belong:

```
#include <visp3/core/vpColVector.h>
#include <visp3/core/vpHomogeneousMatrix.h>
#include <visp3/blob/vpDot2.h>
#include <visp3/mbt/vpMbEdgeTracker.h>

int main()
{
  vpColVector v(6);
  vpHomogeneousMatrix cMo;
  vpDot2 blob;
  vpMbEdgeTracker mbt;
}
```
It becomes clear that to build this example we need ViSP 3.0.0 _core_, _blob_ and _mbt_ modules.

