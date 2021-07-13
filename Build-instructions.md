This project can be compiled natively on the board as well as cross-compiled from a host device. Find both sections explained below.

# Native compilation
This approach allows you to build the project directly onto the target board, without the need for a host device; the steps to follow in order to compile natively are:

1. Clone the project
```
git clone https://github.com/TexasInstruments/edgeai-gst-plugins.git
```
2. Create a build directory
```
mkdir build && cd build
```
3. Configure and build the project
```
meson .. --prefix=/usr -Dpkg_config_path=../pkgconfig
ninja
ninja install
```
For different configuration refer to the following table:
| Configuration Option     | Description                 |
|--------------------------|-----------------------------|
| --prefix \<path\>          | Set the installation path   |
| -Dpkg_config_path=\<path\> | Set the pkg config path     |
| -Dtests=true             | Build tests                 |
| -Dexamples=true          | Build examples              |
| -Ddoc=true               | Enable hotdoc documentation |
| -Dprofiling=true         | Enable profiling building   |

# Cross compilation

1. Clone the project
```
git clone https://github.com/TexasInstruments/edgeai-gst-plugins.git
```
2. Set the path to the SDK
```
PSDKR_PATH=<path-to-sdk>
```
3. Create a build directory
```
mkdir build && cd build
```
4. Create an environment
```
source ../crossbuild/environment  "${PWD}"/.. "${PWD}"  "${PSDKR_PATH}"
```
5. Build the project
```
meson .. --prefix=$PWD/deploy/gst-tiovx --cross-file crossbuild/aarch64.ini --cross-file ../crossbuild/crosscompile.txt
ninja
ninja install
```
This will generate all the required libraries, they can be manually copied to the board or they can be packaged into a `deb` file for easier installation like so:
```
ninja debfile
```
Once the `.deb` file is generated, it can be copied to the board and installed there or it can be added to the target filesystem before flashing like so:
```
dpkg -x deploy/gst-tiovx.deb $PSDKR_PATH/targetfs/usr/
``` 