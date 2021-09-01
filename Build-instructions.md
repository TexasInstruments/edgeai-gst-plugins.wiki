This project can be built natively in the board as well as cross-compiled from a host device. Find both sections explained below.

# Native compilation
This approach allows you to build the project directly onto the target board, without the need for a host device; the steps to follow in order to compile natively are:

1. Clone the project
```
git clone https://github.com/TexasInstruments/edgeai-gst-plugins.git
cd edgeai-gst-plugins
```
2. Configure, build and install the project
```
meson build --prefix=/usr -Dpkg_config_path=pkgconfig
ninja -C build 
ninja -C build test
ninja -C build install
```
For different configurations refer to the following table:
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
cd edgeai-gst-plugins
```
2. Set the path to the SDK
```
PSDKR_PATH=/path/to/the/ti-processor-rsdk
```
3. Create a build directory
```
mkdir build && cd build
```
4. Customize build for your SDK
```
../crossbuild/environment $PSDKR_PATH > aarch64-none-linux-gnu.ini
```
5. Configure and build the project
```
meson .. --cross-file aarch64-none-linux-gnu.ini --cross-file ../crossbuild/crosscompile.ini
ninja
DESTDIR=$PSDKR_PATH/targetfs ninja install
```
The `DESTDIR` variable specifies the root directory where the files will be installed; the command used above will install them in the `targetfs` for flashing; however, they can be installed somewhere else and then manually copied to the board.

Alternatively the project files can be packaged into a `deb` file for easier installation like so:
```
ninja debfile
```
Once the `.deb` file is generated, it can be copied to the board and installed there or it can be added to the target filesystem before flashing like so:
```
dpkg -x deploy/gst-tiovx.deb $PSDKR_PATH/targetfs
```

# Compiling the Project Natively inside the PSDK RTOS Docker container

1. Build Docker container
```bash
cd /opt/edge_ai_apps/docker
./docker_build.sh
./docker_run.sh
cd /opt/edge_ai_apps
./docker_run.sh
```
2. Build the GStreamer plugin
```bash
PKG_CONFIG_SYSROOT_DIR=/host PKG_CONFIG_LIBDIR=/host/usr/lib/pkgconfig/ meson build --prefix=/host/usr -Dpkg_config_path=pkgconfig
ninja -C build
ninja -C build install
```
3. Configure the environment
```bash
export LD_LIBRARY_PATH=$LD_LIBRARY_PATH:/host/usr/lib/edgeai-tiovx-modules/:/host/usr/lib/aarch64-linux-gnu # This will also be needed before running the element in another terminal for example
ldconfig
# Since ninja will install these to the host you'll also need to call the following command before running a pipeline. "/host/usr/lib/aarch64-linux-gnu/gstreamer-1.0/" is not a standard GStreamer installation path
export GST_PLUGIN_PATH=$GST_PLUGIN_PATH:/host/usr/lib/aarch64-linux-gnu/gstreamer-1.0/
```
3. Test plugin is loaded correctly
```bash
gst-inspect-1.0 tiovx
```
