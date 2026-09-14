## Github Actions

TODO:
- Add `macos-linux-windows-pixi.yml`
- Add `nix.yml`
- Add `ubuntu-dep-src.yml` and `ubuntu-ogre-src.yml`

### Identified redundancies

- between `ubuntu-sanitizers.yml` and `ubuntu-ustk.yml`
- between `macos-linux-namespace.yml` and `ubuntu-dep-apt.yml`
- between `ubuntu-dep-src.yml` and `ubuntu-ogre-src.yml`
- between `coverage.yml` and `valgrind.yml`
- between `macos-linux-windows-pixi.yml` and `windows-clang.yml` and `windows-msvc.yml`. We could remove `windows-clang.yml` and `windows-msvc.yml`

### Runner to keep
- `ubuntu-isolated.yml`
- `ros.yml`
- `macos-linux-windows-pixi.yml`

### Modifications

- Merged `ubuntu-dep-src.yml` and `ubuntu-ogre-src.yml` into `ubuntu-dep-src.yml` 

- Removed `ubuntu-ogre-src.yml`, `coverage.yml`, `windows-clang.yaml` and `windows-msvc.yaml`

## GHA build times and specific keywords to skip GHA

See [PR #1823](https://github.com/lagadic/visp/pull/1823).

Some specific keywords in the commit message allow for enabling/disabling long CI running time:
- `[SKIP-CI ALL]` concerned GHA are not run (GHA that runs fast does not have this filtering option)
- `[SKIP-CI UBUNTU-DEP-SRC]` to skip Ubuntu-dep-src GHA
- `[ENABLE-CI UBUNTU-DEP-SRC]` to be used with `[SKIP-CI ALL]` to enable a specific GHA

Git reword can be used to remove these keywords in the commit message afterward ([Changing a commit message](https://docs.github.com/en/pull-requests/committing-changes-to-your-project/creating-and-editing-commits/changing-a-commit-message)):
- `git rebase -i HEAD~N`
- `r` (for reword)
- `git push --force-with-lease`

Can be overengineering. The other option is quite straightforward:
- just delete the yaml file and push

The time taken for the CI can be really big, an example with some approximately timing:

| Runner name | Number of jobs | Approx running time for each job | Total running time | Skip CI Keyword (`[SKIP-CI/ENABLE-CI + <>]`) |
|---|---|---|---|---|
| CI - Coverage via Pixi | 3 | ~1h10 |   | [PIXI-COV] |
| CI - MacOS/Linux/Windows via Pixi | 12 |   | ~2h10 | [PIXI] |
| iOS | 1 | ~7 min |   |   |
| MacOS | 2 | ~40 min |   | [MACOS] |
| MacOS-Linux-Namespace | 2 | ~30 min |   | [MACOS-LINUX-NS] |
| Nix CI | 2 | ~25 min |   |   |
| Other-architectures | 2 | ~2h10 |   | [OTHER-ARCH] |
| Other-architectures-isolated | 4 |   | ~3h40 | [OTHER-ARCH-ISOLATED] |
| ROS | 3 | ~20 min |   | [ROS] |
| ~~Ubuntu-3rdparty~~ | ~~4~~ | <s>~10 min</s> |   |   |
| ~~Ubuntu-contrib~~ | ~~4~~ | <s>~10 min</s> |   |   |
| Ubuntu-dep-apt | 24 |   |  ~2h50 | [UBUNTU-DEP-APT] |
| Ubuntu-dep-src | 2 | ~2h |   | [UBUNTU-DEP-SRC] |
| Ubuntu-isolated | 1 | ~10 min |   |   |
| Ubuntu-python-bindings-venv | 1 | ~13 min |   |   |
| Ubuntu-ustk | 2 | ~20 min |   | [UBUNTU-USTK] |
| Ubuntu-valgrind | 1 | ~1h5 |   | [UBUNTU-VALGRIND] |
| Ubuntu-sanitizers | 4 | ~20 min |   | [UBUNTU-SANITIZERS] |

"Total running time" (when the time between different jobs are too different) corresponds to the total time to run all the jobs in a GHA file:
- the total time is not the sum of the elapsed times of all the jobs &rarr; concurrent runners
- the total time incorporates also the time for a GHA to have an available runner (2 jobs for a GHA that takes 10 min each &rarr; the total time is not necessarily 20 min)

### Target: Ubuntu x86_64

| Debian Package | macos-linux-windows-pixi.yml|ubuntu-sanitizers.yml| ubuntu-dep-apt.yml| ubuntu-isolated.yml | coverage-pixi.yml+<br>valgrind.yml| macos-linux-namespace.yml | ros.yml | ubuntu-dep-src | ubuntu-venv | ubuntu-ustk
|---	                               |:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
| Ubuntu version                       | all | latest | 22.04<br>latest | latest | latest | latest | 20.04 noetic<br>22.04 humble<br>24.04 jazzy|     |     | latest |
| c++ standard                         |     |     | 98,11,17| 17    |     |     |     |     |     |     |
| doxygen                              | x   |     |     |     |     |     |     |     |     |     |
| gfortran ?                           |     |     |     |     |     |     |     |     |     |     |
| libblas-dev                          | x   | (x) |     |     |     |     |     |     |     |     |
| libcblas                             | x   |     |     |     |     |     |     |     |     |     |
| libcomedi-dev                        |     |     | x   |     |     |     |     |     |     |     |
| libcoin-dev                          | x   |     | x   |     |     |     |     |     |     |     |
| libdc1394-dev                        | x   |     |     |     |     |     |     | x   | x   | x   |
| libeigen3-dev                        | x   | x   | x   |     | x   | x   |     | x   | x   | x   |
| libfreenect-dev                      |     |     | x   |     |     |     |     |     |     |     |
| libgtk-2-dev                         | x   |     |     |     |     |     |     |     |     |     |
| libgtk-3-dev ?                       |     |     |     |     |     |     |     | x   |     |     |
| libglfw3-dev ?                       |     |     |     |     |     |     |     | x   |     |     |
| libgl1-mesa-dev ?                    |     |     |     |     |     |     |     | x   |     |     |
| libglu1-mesa-dev ?                   |     |     |     |     |     |     |     | x   |     |     |
| libjpeg-dev                          |     |     | x   |     |     | x   |     |     |     |     |
| libjpegturbo-dev                     | x   |     |     |     |     |     |     |     |     |     |
| liblapack-dev                        | x   | x   | x   |     | x   | x   |     | x   | x   | x   |
| liblapacke ?                         | x   |     |     |     |     |     |     |     |     |     |
| libomp-dev                           | x   |     |     | x   |     |     |     |     |     |     |
| libogre-dev                          | x   |     | x   |     |     |     |     | src |     |     |
| libopenblas-dev                      |     | x   | x   |     | x   |     |     |     | x   | x   |
| libopencv-dev                        | x   | x   | x   |     | x   | x   |     | src | x   | x   |
| libpcl-dev                           | x   |     | x   |     |     | x   |     | src |     |     |
| libpng-dev                           | x   |     | x   |     |     | x   |     |     |     |     |
| libpthread-stubs0-dev                |     |     |     |     |     | x   |     |     |     |     |
| librealsense-dev                     | x   |     |     |     |     |     |     | src |     |     |
| librtde-dev                          |     |     | x   |     |     |     |     | src |     |     |
| libssl-dev ?                         |     |     |     |     |     |     |     | x   |     |     |
| libusb-1.0-0-dev                     |     |     |     |     |     |     |     | x   |     |     |
| libv4l-dev                           |     | x   | x   |     | x   | x   |     | x   | x   | x   |
| libx11-dev                           | x   | x   | x   |     | x   | x   |     | x   | x   | x   |
| libxml2                              | x   |     |     |     |     |     |     |     |     |     |
| libzbar-dev                          | x   |     |     |     | x   | x   |     |     |     |     |
| nlohmann-json3-dev                   | x   | x   | x   |     | x   | x   |     | x   | x   | x   |
| pkg-config                           | x   |     |     |     |     |     |     | x   |     |     |
| valgrind                             |     |     |     |     | (x) |     |     |     |     |     |
| BUILD_DEPRECATED_FUNCTIONS           |     |     |     |     | OFF | OFF |     |     | OFF |     |
| BUILD_DEMOS                          |     | OFF | OFF |     |     |     |     |     | OFF |     |
| BUILD_EXAMPLES                       |     | OFF | OFF |     |     |     |     |     | OFF |     |
| BUILD_JAVA                           | OFF |     |     | OFF |     |     |     |     | ON  | ON  |
| BUILD_MODULE_visp_python_bindings    | ON  | OFF | OFF | OFF | ON  | OFF | OFF | OFF | ON  | OFF |
| BUILD_MODULE_visp_rbt                | ON  | OFF | OFF | OFF | ON  | OFF | OFF | OFF | OFF | OFF |
| BUILD_TESTS                          |     | OFF | OFF |     |     |     |     |     | OFF |     |
| BUILD_TUTORIALS                      |     | OFF | OFF |     |     |     |     |     | OFF |     |
| ENABLE_VISP_NAMESPACE                |     |     |     |     |     | ON  |     |     |     |     |
| ENABLE_EXPLICIT_KEYWORD              |     |     |     |     |     | ON  |     |     |     |     |
| USE_BLAS/LAPACK                      |     |     |     | OFF |     |     |     |     |     |     |
| USE_JPEG                             |     |     |     | OFF |     |     |     |     |     |     |
| USE_PNG                              |     |     |     | OFF |     |     |     |     |     |     |
| USE_X11                              |     |     |     | OFF |     |     |     |     |     |     |
| USE_XML2                             |     |     |     |     |     |     |     |     |     |     |
| camera_localization (cmake)          |     | x   |     |     |     |     |     | x   |     |     |
| visp_contrib                         |     |     | x   |     |     |     |     |     |     |     |
| ustk                                 |     |     |     |     |     |     |     |     |     | x   |
| ustk-sample                          |     |     |     |     |     |     |     |     |     | x   |
| visp_sample (cmake)                  |     |     | x   |     |     |     |     |     |     |     |
| visp_sample (pkg-config visp.pc)     |     |     | x   |     |     |     |     |     |     |     |
| visp_sample (pkg-config visp-config) |     |     | x   |     |     |     |     |     |     |     |
| visp_started (cmake)                 |     |     | x   |     |     |     |     | x   |     |     |

### Target: Ubuntu aarch64, riscv64, ppc64le, s390x

| Debian Package | other-arch-isolated.yml | other-arch.yml | 
|---	                     |:---:|:---:|
| Ubuntu version             |latest|latest|
| Target                     |aarch64<br>riscv64<br>ppc64le<br>s390x | aarch64<br>s390x |
| gfortran ?                 |     | x   |
| libdc1394-dev              |     | x   |
| libeigen3-dev              |     | x   |
| libgtk-3-dev ?             |     | x   |
| libglfw3-dev ?             |     | x   |
| libgl1-mesa-dev ?          |     | x   |
| libglu1-mesa-dev ?         |     | x   |
| libjpeg-dev                |     |     |
| liblapack-dev              |     | x   |
| libopenblas-dev            |     | x   |
| libopencv-dev              |     | x   |
| libpcl-dev                 |     |     |
| libpng-dev                 |     |     |
| libpthread-stubs0-dev      |     |     |
| libusb-1.0-0-dev           |     | x   |
| libssl-dev ?               |     | x   |
| libv4l-dev                 |     | x   |
| libx11-dev                 |     | x   |
| libzbar-dev                |     |     |
| nlohmann-json3-dev         |     |     |
| pkg-config                 |     | x   |
| BUILD_DEPRECATED_FUNCTIONS |     |     |
| BUILD_DEMOS                | OFF | OFF |
| BUILD_EXAMPLES             | OFF | OFF |
| BUILD_JAVA                 | OFF | OFF |
| BUILD_MODULE_visp_java     |     | OFF |
| BUILD_TUTORIALS            | OFF | OFF |
| ENABLE_VISP_NAMESPACE      |     |     |
| ENABLE_EXPLICIT_KEYWORD    |     |     |
| USE_BLAS/LAPACK            | OFF |     |
| USE_JPEG                   | OFF |     |
| USE_PNG                    | OFF |     |
| USE_X11                    | OFF |     |
| USE_XML2                   | OFF |     |


### Target: macOS

| Brew Package | macos-linux-namespace.yml | macos.yml | coverage-pixi.yml | macos-linux-windows-pixi.yml |
|---	                              |:---:	|:---:	|:---:|:---:|
| macOS version                       | latest  | macos-14<br>latest | macos-15-intel<br>latest |  macos-15-intel<br>latest |
| libdc1394                           | x  	| x  	| x   | x   |
| libjpeg-turbo                       | x  	| x  	| x   | x   |
| librealsense                        | x  	| x  	| x   | x   |
| nlohmann-json                       | x  	| x  	| x   | x   |
| opencv                              | x  	|   	| x   | x   |
| pcl                                 | x  	| x  	| x   | x   |
| pkg-config                          | x  	| x  	| x   | x   |
| png                                 | x 	| x  	| x   | x   |
| zbar                                | x  	| x  	| x   | x   |
| USE_BLAS/LAPACK                     | Netlib  |   	|     |     |
| BUILD_DEPRECATED_FUNCTIONS          | OFF  	|   	| OFF |     |
| BUILD_MODULE_visp_python_bindings   | ON      | OFF   | ON  | ON  |
| BUILD_MODULE_visp_rbt               | ON      | OFF   | ON  | ON  |
| ENABLE_VISP_NAMESPACE               | ON  	|   	| ON  | ON  |
| ENABLE_EXPLICIT_KEYWORD             | ON  	|   	|     |     |
| visp-sample (cmake)                 |         | yes 	|     |     |
| visp-sample (pkg-config visp.pc)    |         | yes 	|     |     |
| visp-sample (pkg-config visp-config)|         | yes 	|     |     |



### Target: iOS

| Brew Package | ios.yml<br>macos-latest|
|---	       |:---:	    |
| python       | x  	    |