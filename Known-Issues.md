## Python Applications
When executing a Python application with UHD Extensions installed, it is required to first pre-load the extension libraries. Additionally, the UHD library must be loaded to ensure the exported symbols required by the extension libraries can be resolved.

The following is the recommended command to pre-load UHD and the extension library.
```console
export LD_PRELOAD=[UHD_PREFIX]/lib/libuhd.so:/[UHD_PREFIX]/lib/libsc2430.so:${LD_PRELOAD}
```

The following error is observed if the extension library is not pre-loaded:
> Error: EnvironmentError: OSError: dlopen failed to load "[UHD_PREFIX]/lib/libsc2430.so"

The following error is observed when pre-loading the extension library without first loading libuhd.so:
> /usr/bin/python3: symbol lookup error: [UHD_PREFIX]/lib/libsc2430.so: undefined symbol: <name_of_symbol>

## X410 SPI Communication
### UHD 4.10 SPI Peripherals limited to 2 at a time
The UHD 4.10 release has a separate issue on the X410 where only two SPI peripherals can be used at a time, with the SC2430 utilizing four for normal operation.  This issue shows up as an error upon creation of the extension for radio Slot B returning a PID of 0x0, where it expects 0x901
https://github.com/EttusResearch/uhd/issues/929

### Lockup Error
The X410 has a bug where the SPI interface can lock up preventing successful communication with the SC2430 via the front panel HDMI/GPIO connector.

When communication with the SC2430 fails, the following runtime error is reported from UHD:
> Error: RuntimeError: [sc2430] SPI communication failed! Read PID: 0xffff Expected: 0x901

#### Workaround
Reprogram the X410 FPGA until successful SPI communication is achieved. This may take several attempts.
```console
# Reprogram the X410 FPGA
uhd_image_loader --args type=x4xx,addr=<maintenance address> --fpga-path [UHD_PREFIX]/share/uhd/images/<fpga_bitstream>
# Run an application, to verify SPI communication
[UHD_PREFIX]/lib/uhd/examples/latency_test --args extension=sc2430
```

#### Resolution
NI/Ettus resolved this issue in [UHD 4.5.0.0](https://github.com/EttusResearch/uhd/releases/tag/v4.5.0.0).

### Dropped Transactions
The X410/UHD has a bug where SPI transactions are dropped if received in quick succession. This results in unreliable communication with the SC2430. NI/Ettus has been made aware of this issue.

#### Workaround
As a short-term [solution](https://github.com/SignalCraftTechnologies/SC2430-UHDExtension/commit/3d78f1fa1673ca220b228c4eabbaac4e02a71b1c) to ensure reliable communication, SPI transaction readbacks have been enabled to provide throttling. The consequence of this workaround is an increase in latency (~3 orders of magnitude) when performing successive SPI write transactions.

#### Resolution
NI/Ettus has been informed of the issue, but there is currently no resolution.