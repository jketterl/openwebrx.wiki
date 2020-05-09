The most important part of the OpenWebRX configuration is the `sdrs` section, where the devices and profiles that OpenWebRX works on is set up. The basic structure is a python dictionary, where the device id is the key and the actual device configuration, another python dict, is the value. The profiles are another dictionary, contained as the `profile` key in the individual device configuration:

```python
sdrs = {
    "device_id": {
        "name": "Device name",
        # ... more device configuration here ...
        "profiles": {
            "profile_id": {
                "name": "Profile name",
                # ... more profile configuration here ...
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
        # ... more device configuration here ...
        "profiles": {
            "profile_id_a": {
                "name": "Profile A",
                # ... more profile configuration here ...
            },
            "profile_id_b": {
                "name": "Profile B",
                # ... more profile configuration here ...
            },
        },
    },
    "device_id_b": {
        "name": "Device B",
        # ... more device configuration here ...
        "profiles": {
            "profile_id_a": {
                "name": "Profile A",
                # ... more profile configuration here ...
            },
            "profile_id_b": {
                "name": "Profile B",
                # ... more profile configuration here ...
            },
        },
    },
}
```

# Configuration options

## Device options

### `name`

Mandatory key. Should be set to a simple, human-readable string that will appear in the OpenWebRX device / dropdown switching dropdown.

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

* `rtl_sdr` devices can pass a serial number
* all devices running on soapy-based implementations need to pass a soapy device identifier format, e.g. `"serial=1234"`

## Profile options

### `name`

Mandatory key. This will appear in the in the OpenWebRX device / dropdown switching dropdown, along with the device name.

### `center_freq`

Mandatory key. Sets the middle frequency for the spectrum to be shown, in Hertz.

### `samp_rate`

Mandatory key. Sets the sampling rate to request from the device, and with that, the bandwidth of the spectrum to be shown. The value must be supported by the device, so please make sure to select one of the available sample rates of your device. You can usually get a list of supported rates using the tools provided with the device, e.g. `SoapySDRUtil --probe`.

### `start_freq`

Mandatory key. Sets the initial frequency to tune when the website is loaded.

### `start_mod`

Optional key. Sets the initial modulation to select when the website is loaded.