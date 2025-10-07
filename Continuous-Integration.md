## Github Actions

TODO:
- Add `macos-linux-windows-pixi.yml`
- Add `nix.yml`

### Target: Ubuntu

| Debian Package | coverage.yml<br>ubuntu-latest<br>x86_64| macos-linux-namespace.yml<br>ubuntu-latest<br>x86_64| other-arch-isolated.yml<br>ubuntu-latest<br>aarch64 | other-arch-isolated.yml<br>ubuntu-latest<br>riscv64 | other-arch-isolated.yml<br>ubuntu-latest<br>ppc64le | other-arch-isolated.yml<br>ubuntu-latest<br>s390x | 
|---	                     |:---:	    |:---:	|:---:|:---:|:---:|:---:|
| libdc1394-dev              | x  	    | x  	|     |     |     |     | 
| libeigen3-dev              | x  	    | x  	|     |     |     |     | 
| libjpeg-dev                |    	    | x  	|     |     |     |     | 
| liblapack-dev              | x  	    | x  	|     |     |     |     | 
| libopenblas-dev            | x  	    |   	|     |     |     |     | 
| libopencv-dev              | x 	    | x  	|     |     |     |     | 
| libpcl-dev                 |    	    | x  	|     |     |     |     | 
| libpng-dev                 |    	    | x  	|     |     |     |     | 
| libpthread-stubs0-dev      |    	    | x  	|     |     |     |     | 
| libv4l-dev                 | x  	    | x  	|     |     |     |     | 
| libx11-dev                 | x  	    | x  	|     |     |     |     | 
| libzbar-dev                | x  	    | x  	|     |     |     |     | 
| nlohmann-json3-dev         | x  	    | x  	|     |     |     |     | 
| BUILD_DEPRECATED_FUNCTIONS | OFF  	    | OFF  	|     |     |     |     | 
| BUILD_DEMOS                |              |           | OFF | OFF | OFF | OFF |
| BUILD_EXAMPLES             |              |           | OFF | OFF | OFF | OFF |
| BUILD_JAVA                 |              |           | OFF | OFF | OFF | OFF |
| BUILD_TUTORIALS            |              |           | OFF | OFF | OFF | OFF |
| ENABLE_VISP_NAMESPACE      |  	    | ON  	|     |     |     |     | 
| ENABLE_EXPLICIT_KEYWORD    |  	    | ON  	|     |     |     |     | 
| USE_BLAS/LAPACK            |              |           | OFF | OFF | OFF | OFF |
| USE_JPEG                   |              |           | OFF | OFF | OFF | OFF |
| USE_PNG                    |              |           | OFF | OFF | OFF | OFF |
| USE_X11                    |              |           | OFF | OFF | OFF | OFF |
| USE_XML2                   |              |           | OFF | OFF | OFF | OFF |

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