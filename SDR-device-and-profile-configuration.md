The most important part of the OpenWebRX configuration is the `sdrs` section, where the devices and profiles that OpenWebRX works on is set up. The basic structure is a Python dictionary, where the device id is the key and the actual device configuration, another Python dictonary, is the value. The profiles are another dictionary, contained as the `profile` key in the individual device configuration:

```python
sdrs = {
    "device_id": {
        "name": "Device name",
        # ... device options go here ...
        "profiles": {
            "profile_id": {
                "name": "Profile name",
                # ... profile options go here ...
            },
        },
    },
}
```

It is of course possible to have multiple devices as well as multiple profiles per device, but the corresponding ids must be unique within their respective dictionary:

```python
sdrs = {
    "device_id_a": {
        "name": "Device A",
        # ... device options go here ...
        "profiles": {
            "profile_id_a": {
                "name": "Profile A",
                # ... profile options go here ...
            },
            "profile_id_b": {
                "name": "Profile B",
                # ... more profile options here ...
            },
        },
    },
    "device_id_b": {
        "name": "Device B",
        # ... more device options here ...
        "profiles": {
            "profile_id_a": {
                "name": "Profile A",
                # ... more profile options here ...
            },
            "profile_id_b": {
                "name": "Profile B",
                # ... more profile options here ...
            },
        },
    },
}
```

# Configuration options

## Device options

### `name`

Mandatory key. Should be set to a simple, human-readable string that will appear in the OpenWebRX device / profile switching dropdown.

### `type`

Mandatory key. This tells OpenWebRX what driver to use to access the device. You can check the [supported hardware page](https://github.com/jketterl/openwebrx/wiki/Supported-Hardware) for a list of the supported devices. Possible values for this configuration:

* `rtl_sdr`
* `rtl_sdr_soapy`
* `sdrplay`
* `airspy`
* `airspyhf`
* `fifi_sdr`
* `hackrf`
* `lime_sdr`
* `perseussdr`
* `pluto_sdr`
* `red_pitaya`
* `soapy_remote`
* `uhd`

### `device`

Optional key. This can be used to select a specific device if there is more than one physical device of a certain type connected. The format of this key varies depending on the type of device used.

* `rtl_sdr` devices can pass a serial number (Multiple devices can have the same serial number) you can retrieve the serial number by invoking the 'rtl_eeprom' command for example 'rtl_eeprom -d 0' will give you the first device. If all the devices have the same serial number then you need to set each one to have a unique one again using the 'rtl_eeprom' command, example: 'rtl_eeprom -s 2' This will set the first device with serial number 2, you'll need to unplug the device and plug it back in to see the changes to it. If you want to set a unique one for each device as it's a string, you will need to plug the devices in one at a time with no other device inserted. 
* all devices running on soapy-based implementations need to pass a soapy device identifier format, e.g. `"serial=1234"`

### `ppm`

Optional key. Can be used to offset miscalibrated or uncompensated oscillators, so that the frequency spectrum appears as it is.

### `port`

Optional key. This can be used to force the TCP port used to serve IQ data. This is helpful if you intend to use other, third-party software on the same SDR.

See also: [`rtltcp_compat`](https://github.com/jketterl/openwebrx/wiki/SDR-device-and-profile-configuration#rtltcp_compat)

This setting will be removed in version 0.21, while the `rtltcp_compat` setting will receive the corresponding port number for `rtl_tcp` style setups.

### `always-on`

Optional key. Can be used to force continuous operation of the SDR device. Useful if the device startup is unreliable or unreproducible.

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).

### `services`

Optional key. Can be used to exclude a device from background decoding services. Defaults to `True`, so must be set to `False` to disable decoding on a give device.

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).

### `profiles`

Mandatory key. A dictionary containing one or more profile configurations. See example at the top.

## Device-level Connector source configuration keys

The following keys are available for sources using one of the connectors from the [owrx_connector package](https://github.com/jketterl/owrx_connector).

### `rtltcp_compat`

Optional key. Used to tell the connector to detect incoming connections as `rtl_tcp` style connections and to downsample to 8bit samples, if necessary.

See also: [`port`](https://github.com/jketterl/openwebrx/wiki/SDR-device-and-profile-configuration#port)

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).

Starting with version 0.21, this setting will receive the port number on which you would expect `rtl_tcp` data instead of the current boolean setting.

## Profile options

### `name`

Mandatory key. This will appear in the in the OpenWebRX device / profile switching dropdown, along with the device name.

### `center_freq`

Mandatory key. Sets the middle frequency for the spectrum to be shown, in Hertz.

## Universal keys

The keys that follow can be used both on the device and on the profile level, or even both. The profile level takes precedence over the device level, that way you can set a default value on the device, and only override it in the profiles when needed.

Mandatory universal keys must be set at least on one level for every profile.

### `samp_rate`

Mandatory key. Sets the sampling rate to request from the device, and with that, the bandwidth of the spectrum to be shown. The value must be supported by the device, so please make sure to select one of the available sample rates of your device. You can usually get a list of supported rates using the tools provided with the device, e.g. `SoapySDRUtil --probe`.

### `start_freq`

Mandatory key. Sets the initial frequency to tune when the website is loaded.

### `start_mod`

Optional key. Sets the initial modulation to select when the website is loaded.

### `rf_gain`

Optional key. Set the device gain to the specified value. The exact interpretation is up to the driver, e.g. for devices working with the SoapySDR layer, you can set the individual gains by using the SoapySDR format.

Example for SDRplay devices: `"rf_gain": "RFGR=3,IFGR=20"`.

Example for HackRF devices: `"rf_gain": "VGA=10,LNA=40"`.

Can be set to `"auto"` for those devices that support AGC.

### `lfo_offset`

Optional key. Can be used to offset the received frequency from the displayed frequency, usually used when there is some kind of local oscillator or mixer in the receiver chain.

The basic formula is: `center_freq` + `lfo_offset` = actual frequency on the sdr

Can take negative values.

If this value is set up correctly, all other frequencies in the configuration as well as the displayed frequency in the website are the actual frequencies received.

### `waterfall_min_level` and `waterfall_max_level`

Optional keys. These options are used to set up the dynamic range the waterfall should display.

The best way to set these values is to adjust the waterfall sliders to your liking in a running session, and then hover over the sliders with the mouse pointer to get the corresponding values.

### `initial_squelch_level`

Optional key. Can be used to set the squelch level of the demodulator on initial browser load.

### `schedule`

Optional key. Used to set up a schedule for [background decoding](https://github.com/jketterl/openwebrx/wiki/Background-decoding).

## Universal Connector source configuration keys

The following keys are available for sources using one of the connectors from the [owrx_connector package](https://github.com/jketterl/owrx_connector).

### `iqswap`

Optional key. Can be used to swap I and Q samples, which results in a reversal of the frequency spectrum. Useful in combination with mirroring mixers / oscillators.

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).

## SoapySDR specific keys

### `antenna`

Allows to select between the SDR inputs, if available. Please consult `SoapySDRUtil --probe` to get a list of available options.

## Type specific keys

Some device types support hardware specific options. You may need to check the device documentation to understand the meaning of these parameters.

### `bias_tee`

Available on `rtl_sdr`, `rtl_sdr_soapy`, `sdrplay`, `airspy`, `hackrf`

Can be used to turn the Bias-Tee power supply on the device on. 

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).

### `direct_sampling`

Available on `rtl_sdr`, `rtl_sdr_soapy`

This option controls the direct sampling mode available on RTL-SDR Blog v3 devices. Possible values:
* `0`: disabled
* `1`: direct sampling via I-input
* `2`: direct sampling via Q-input

### `tuner_freq`

Available on `perseussdr`

### `rf_notch` and `dab_notch`

Available on `sdrplay`

Used to control the broadcast band filters available on SDRplay devices.

### `if_mode`

Available on `sdrplay`

### `bitpack`

Available on `airspy`

Used to tell the driver to pack two 12-bit samples into 3 bytes to save USB bandwidth.

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).

### `attenuator`

Available on `perseussdr`

### `adc_preamp`

Available on `perseussdr`

### `adc_dither`

Available on `perseussdr`

### `wideband`

Available on `perseussdr`

### `remote`

Available on `soapy_remote`, `rtl_tcp` and `runds`.

Specifies how to connect to the receiver over the network. Format is `host:port`, where host can be any resolve name or IP address. The individual implementations have different behavior when either host or port is left out, but host typically defaults to localhost, port typically defaults to the default port of the protocol (e.g. 1234 for rtl_tcp, 5555 for runds)

### `remote_driver`

Available on `soapy_remote`.

Optional key. Specifies the driver to be used by the remote instance of the SoapySDRServer.

### `protocol`

Available on `runds`

Optional key. Specifies which protocol implementation should be used. Supported values are `eb200` and `ammos`. Defaults to `eb200`.

### `long`

Available on `runds`

Optional key. Switches the connection to 32-bit "long" samples (default is 16-bit).

Boolean option. Set to `True` or `False` (first letter uppercase is mandatory).