## Github Actions

TODO:
- Add `macos-linux-windows-pixi.yml`
- Add `nix.yml`

### Target: Ubuntu x86_64

| Debian Package | coverage.yml<br>ubuntu-latest| macos-linux-namespace.yml<br>ubuntu-latest | ros.yml<br>ubuntu 20.04<br>noetic | ros.yml<br>ubuntu 22.04<br>humble |ros.yml<br>ubuntu 24.04<br>jazzy |
|---	                     |:---:	    |:---:	|:---:|:---:|:---:|
| gfortran ?                 |   	    |    	|     |     |     |
| libdc1394-dev              | x  	    | x  	|     |     |     |
| libeigen3-dev              | x  	    | x  	|     |     |     |
| libgtk-3-dev ?             |    	    |   	|     |     |     |
| libglfw3-dev ?             |    	    |   	|     |     |     |
| libgl1-mesa-dev ?          |    	    |   	|     |     |     |
| libglu1-mesa-dev ?         |    	    |   	|     |     |     |
| libjpeg-dev                |    	    | x  	|     |     |     |
| liblapack-dev              | x  	    | x  	|     |     |     |
| libopenblas-dev            | x  	    |   	|     |     |     |
| libopencv-dev              | x 	    | x  	|     |     |     |
| libpcl-dev                 |    	    | x  	|     |     |     |
| libpng-dev                 |    	    | x  	|     |     |     |
| libpthread-stubs0-dev      |    	    | x  	|     |     |     |
| libusb-1.0-0-dev           |    	    |   	|     |     |     |
| libssl-dev ?               |    	    |    	|     |     |     |
| libv4l-dev                 | x  	    | x  	|     |     |     |
| libx11-dev                 | x  	    | x  	|     |     |     |
| libzbar-dev                | x  	    | x  	|     |     |     |
| nlohmann-json3-dev         | x  	    | x  	|     |     |     |
| pkg-config                 |    	    |   	|     |     |     |
| BUILD_DEPRECATED_FUNCTIONS | OFF  	    | OFF  	|     |     |     |
| BUILD_DEMOS                |              |           |     |     |     |
| BUILD_EXAMPLES             |              |           |     |     |     |
| BUILD_JAVA                 |              |           |     |     |     |
| BUILD_MODULE_visp_java     |              |           |     |     |     |
| BUILD_TUTORIALS            |              |           |     |     |     |
| ENABLE_VISP_NAMESPACE      |  	    | ON  	|     |     |     |
| ENABLE_EXPLICIT_KEYWORD    |  	    | ON  	|     |     |     |
| USE_BLAS/LAPACK            |              |           |     |     |     |
| USE_JPEG                   |              |           |     |     |     |
| USE_PNG                    |              |           |     |     |     |
| USE_X11                    |              |           |     |     |     | 
| USE_XML2                   |              |           |     |     |     |

### Target: Ubuntu aarch64, riscv64, ppc64le, s390x

| Debian Package | other-arch-isolated.yml<br>ubuntu-latest<br>aarch64 | other-arch.yml<br>ubuntu-latest<br>aarch64 | other-arch-isolated.yml<br>ubuntu-latest<br>riscv64 | other-arch-isolated.yml<br>ubuntu-latest<br>ppc64le | other-arch-isolated.yml<br>ubuntu-latest<br>s390x | other-arch.yml<br>ubuntu-latest<br>s390x | 
|---	                     |:---:|:---:|:---:|:---:|:---:|:---:|
| gfortran ?                 |     | x   |     |     |     | x   |
| libdc1394-dev              |     | x   |     |     |     | x   |
| libeigen3-dev              |     | x   |     |     |     | x   |
| libgtk-3-dev ?             |     | x   |     |     |     | x   |
| libglfw3-dev ?             |     | x   |     |     |     | x   |
| libgl1-mesa-dev ?          |     | x   |     |     |     | x   |
| libglu1-mesa-dev ?         |     | x   |     |     |     | x   |
| libjpeg-dev                |     |     |     |     |     |     |
| liblapack-dev              |     | x   |     |     |     | x   |
| libopenblas-dev            |     | x   |     |     |     | x   |
| libopencv-dev              |     | x   |     |     |     | x   |
| libpcl-dev                 |     |     |     |     |     |     |
| libpng-dev                 |     |     |     |     |     |     |
| libpthread-stubs0-dev      |     |     |     |     |     |     |
| libusb-1.0-0-dev           |     | x   |     |     |     | x   |
| libssl-dev ?               |     | x   |     |     |     | x   |
| libv4l-dev                 |     | x   |     |     |     | x   |
| libx11-dev                 |     | x   |     |     |     | x   |
| libzbar-dev                |     |     |     |     |     |     |
| nlohmann-json3-dev         |     |     |     |     |     |     |
| pkg-config                 |     | x   |     |     |     | x   |
| BUILD_DEPRECATED_FUNCTIONS |     |     |     |     |     |     |
| BUILD_DEMOS                | OFF | OFF | OFF | OFF | OFF | OFF |
| BUILD_EXAMPLES             | OFF | OFF | OFF | OFF | OFF | OFF |
| BUILD_JAVA                 | OFF | OFF | OFF | OFF | OFF | OFF |
| BUILD_MODULE_visp_java     |     | OFF |     |     |     | OFF |
| BUILD_TUTORIALS            | OFF | OFF | OFF | OFF | OFF | OFF |
| ENABLE_VISP_NAMESPACE      |     |     |     |     |     |     |
| ENABLE_EXPLICIT_KEYWORD    |     |     |     |     |     |     |
| USE_BLAS/LAPACK            | OFF |     | OFF | OFF | OFF |     |
| USE_JPEG                   | OFF |     | OFF | OFF | OFF |     |
| USE_PNG                    | OFF |     | OFF | OFF | OFF |     |
| USE_X11                    | OFF |     | OFF | OFF | OFF |     |
| USE_XML2                   | OFF |     | OFF | OFF | OFF |     |

### Target: macOS

| Brew Package | macos-linux-namespace.yml<br>macos-latest | macos.yml<br>macos-14 | macos.yml<br>macos-latest |
|---	                              |:---:	|---	|---	|
| libdc1394                           | x  	| x  	| x  	|
| libjpeg-turbo                       | x  	| x  	| x  	|
| librealsense                        | x  	| x  	| x  	|
| nlohmann-json                       | x  	| x  	| x  	|
| opencv                              | x  	|   	| x  	|
| pcl                                 | x  	| x  	| x  	|
| pkg-config                          |    	| x  	| x  	|
| png                                 |   	| x  	| x  	|
| zbar                                | x  	| x  	| x  	|
| USE_BLAS/LAPACK                     | Netlib  |   	|   	|
| BUILD_DEPRECATED_FUNCTIONS          | OFF  	|   	|   	|
| ENABLE_VISP_NAMESPACE               | ON  	|   	|   	|
| ENABLE_EXPLICIT_KEYWORD             | ON  	|   	|   	|
| visp-sample (cmake)                 |         | yes 	| yes  	|
| visp-sample (pkg-config visp.pc)    |         | yes 	| yes  	|
| visp-sample (pkg-config visp-config)|         | yes 	| yes  	|



### Target: iOS

| Brew Package | ios.yml<br>macos-latest|
|---	       |:---:	    |
| python       | x  	    |