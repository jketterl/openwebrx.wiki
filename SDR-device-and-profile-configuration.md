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