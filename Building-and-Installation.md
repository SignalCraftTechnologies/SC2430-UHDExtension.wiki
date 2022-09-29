## Requirements
UHD 4.3.0.0 is required to build and install the SC2430 Extension.

See the [UHD documentation](https://files.ettus.com/manual/page_build_guide.html) for details related to dependencies.

## Build Instructions (Unix)
### Generate Makefiles
The procedure to build the SC2430 Extension is similar to that of the UHD source. To build the extension library source, use CMake to generate Makefiles.

```
cd <sc2430-extension-path>
mkdir build && cd build
cmake ../
```
As typical, additional configuration parameters can be provided to CMake. The Extension is built against UHD, therefore, a non-default UHD prefix must be specified as shown below.

```
cmake ../ -DCMAKE_INSTALL_PREFIX=<install-path>
```
### Build and Install
The SC2430 extension is installed into the UHD directory *UHD_PREFIX/share/uhd/modules/*. The Extension Library will be loaded automatically at runtime by UHD.
```
make
sudo make install
```