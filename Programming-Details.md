## Usage
Similar to other USRP hardware, the SCM is controlled using the UHD software. To control the SCM in C++ applications, simply create a *multi_usrp* instance for the X410 and specify the SC2430 extension.

```c++
auto usrp = uhd::usrp::multi_usrp::make("type=x4xx, extension=sc2430");
```

### Advanced
For advanced control of the SCM, obtain a reference to the SC2430 extension.

```c++
#include <sc2430/sc2430.hpp>

auto scm = usrp->get_extension<scm::sc2430>(uhd::direction_t::RX_DIRECTION, 0);
scm->write_reg(0x07, 0x1234);
auto value = scm->read_reg(0x07);
// ...
```

Using RFNoC, the radio is controlled independently of the SC2430 extension. Obtain an instance to the SC2430 extension to configure and control both the Radio and SCM, similar to *uhd::usrp::multi_usrp*.

```c++
#include <sc2430/sc2430.hpp>

auto graph = uhd::rfnoc::rfnoc_graph::make("type=x4xx");
auto radio = graph->get_block<uhd::rfnoc::radio_control>(std::string("0/Radio#1"));
auto scm = scm::sc2430::make({radio, graph->get_mb_controller()});

// Set the gain of the SCM and Radio, distributing the gain for best performance.
scm->set_rx_gain(50);
// Set the gain of the Radio only.
radio->set_rx_gain(10, 0);
```

## Filter Control
The frequency specified to the SC2430 extension determines the Filter selection. Filtering is bypassed if the frequency specified does not fall within the bandwidth of the available filters.

The following API methods set/get the TX and RX frequency.

```c++
// For Multi USRP
uhd::usrp::multi_usrp::set_rx_freq();
uhd::usrp::multi_usrp::get_rx_freq();
uhd::usrp::multi_usrp::set_tx_freq();
uhd::usrp::multi_usrp::get_tx_freq();
// For RFNoC, use SC2430
scm::sc2430::set_rx_frequency();
scm::sc2430::get_rx_frequency();
scm::sc2430::set_tx_frequency();
scm::sc2430::get_tx_frequency();
```

### 5G/NR Bands
The SCM filter selection is designed and optimized for the following 5G/NR bands. 

```
n39, n34, n38, n40, n41, n46, n47, n48, n77, n78, n79, n96
```

### Manual Control
The frequency-specified filter selection can be optionally overridden. This enables manual control of the filter selection.

For example, disable the 5G/NR band filter and enable the 'bypass' path for all frequencies:

```c++
// For Multi USRP
uhd::tune_request_t request(2350e6);        // Sets the radio frequency
request.args = "band=bypass";               // Sets band filter to 'bypass'
usrp->set_rx_freq(request, 0);              // Programs the frequency and bypasses the band filter
usrp->set_rx_freq(2350e6, 0);               // Programs the frequency and restores the default NR band filter selection, 'n40'
// For RFNoC, use SC2430
scm->set_rx_tune_args("band=bypass", 0);    // Sets band filter to 'bypass'
scm->set_rx_frequency(2350e6, 0);           // Programs the radio frequency and bypasses the band filter
scm->set_rx_tune_args("", 0);               // Restores the default NR band filter selection, 'n40'
scm->set_rx_frequency(2350e6, 0);           // Programs the frequency and the default NR band filter, 'n40'
```

## Gain Control
The SCM provides additional gain to further amplify or attenuate the TX and RX signals. When setting the *Gain* or *[Power Reference](https://files.ettus.com/manual/page_power.html)*, the SC2430 extension distributes the gain between the SCM and X410 to ensure the best performance is achieved.

The overall gain range is not consistent across all operating frequencies. The combined gain range of the SCM and X410 is determined using the following API calls.

```c++
// For Multi USRP
uhd::usrp::multi_usrp::get_rx_gain_range();
uhd::usrp::multi_usrp::get_tx_gain_range();
// For RFNoC, use SC2430
scm::sc2430::get_rx_gain_range();
scm::sc2430::get_tx_gain_range();
```

### RX Gain
The procedure implemented by the SC2430 extension for setting the RX gain is as follows:
1. Set the SCM gain first while minimizing the X410 gain.
2. Once the SCM gain is maximized, assign the additional gain to the X410.

The following API methods set/get the RX gain.
```c++
// For Multi USRP
uhd::usrp::multi_usrp::set_rx_gain();
uhd::usrp::multi_usrp::get_rx_gain();
// For RFNoC, use SC2430
scm::sc2430::set_rx_gain();
scm::sc2430::get_rx_gain();
```

### RX Power Reference
When using the SC2430 extension, the RX Power Reference specified is with respect to the SCM antenna port (ANT) rather than the X410 RX port.

The following API methods set/get the RX Power Reference.
```c++
// For Multi USRP
uhd::usrp::multi_usrp::set_rx_power_reference();
uhd::usrp::multi_usrp::get_rx_power_reference();
// For RFNoC, use SC2430
scm::sc2430::set_rx_power_reference();
scm::sc2430::get_rx_power_reference();
```

### TX Gain
The procedure implemented by the SC2430 extension for setting the TX gain is as follows:
1. Set the X410 gain first while minimizing the SCM gain.
   - The X410 output power is limited to avoid signal distortion.
2. Once the X410 distortion limit is reached, assign the additional gain to the SCM.
3. Once the SCM gain is maximized, assign the additional gain to the X410.
   - Further increase of the X410 output power may distort the signal.
   - The X410 output power is limited to avoid damage to the SCM TX Input.

The following API methods set/get the TX Gain.
```c++
// For Multi USRP
uhd::usrp::multi_usrp::set_tx_gain();
uhd::usrp::multi_usrp::get_tx_gain();
// For RFNoC, use SC2430
scm::sc2430::set_tx_gain();
scm::sc2430::get_tx_gain();
```

### TX Power Reference
When using the SC2430 extension, the TX Power Reference specified is with respect to the SCM antenna port (ANT) rather than the X410 TX port.

The following API methods set/get the TX Power Reference.
```c++
// For Multi USRP
uhd::usrp::multi_usrp::set_tx_power_reference();
uhd::usrp::multi_usrp::get_tx_power_reference();
// For RFNoC, use SC2430
scm::sc2430::set_tx_power_reference();
scm::sc2430::get_tx_power_reference();
```

### Synchronization

Synchronization between various UHD devices is achieved using [Timed Commands](https://uhd.readthedocs.io/en/latest/page_sync.html). Similar to other devices supported by UHD, the SC2430 extension supports the use of Timed Commands. The SCM is controlled over the SPI interface, resulting in a small communication delay that can be observed using Timed Commands.

 Precise timing control of the RF signal gain can be achieved using the UHD *Timed Command* and SC2430 *Gain Update* features. The SC2430 *Gain Update* feature allows for the gain setting to be written to the devices without changing the RF gain. Once the Command Timer has elapsed, a latch signal triggers the SCM to apply the previously written gain setting, changing the RF gain.

```c++
// Obtain an Advanced Control reference to the SCM
// ...

// Reset the Command Timer
usrp->clear_command_time();
// Disable gain updates for CH0
scm->set_gain_updates(false, 0);
// Set the new gain setting, the RF gain is not changed.
scm->set_tx_gain(10, 0);
// Set Command Timer to 100 msec from now
usrp->set_command_time(usrp->get_time_now() + uhd::time_spec_t(100e-3));
// Enable gain updates for CH0.
// The RF gain setting is applied once the Command Timer has elapsed.
scm->set_gain_updates(true, 0);
```
