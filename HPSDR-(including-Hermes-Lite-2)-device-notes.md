# Setup

Support for HPSDR receivers (including the [Hermes-Lite 2](https://github.com/softerhardware/Hermes-Lite2/wiki)) uses the HPSDR connector at https://github.com/jancona/hpsdrconnector

## Installing the connector
There are now released binaries, so you no longer have to install Go to build from source. (If you wish to build from source see [the instructions](https://github.com/jancona/hpsdrconnector#building) in the Github README.)

1. Download the proper binary for your OS and architecture from the list below.
2. Place it in your `PATH`.
3. For the Linux and MacOS binaries, you will need to rename the binary to `hpsdrconnector` and make it executable (`chmod +x hpsdrconnector`).
4. Test your installation by running `hpsdrconnector -h`. You should see a usage message.

| Operating System | Executable Name |
| ---------------- | --------------- |
| Windows | [hpsdrconnector.exe](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector.exe)
| Desktop Linux | [hpsdrconnector_linux_amd64](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector_linux_amd64) |
| Raspberry Pi (and other Arm) Linux | [hpsdrconnector_linux_arm](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector_linux_arm) |
| MacOS amd64 | [hpsdrconnector_macos_amd64](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector_macos_amd64) |

## Usage
In order to use hpsdrconnector with OpenWebRX you will need a version of OpenWebRX that supports it. Until OpenWebRX 0.21.0 is released, you will need to follow the [manual installation instructions](https://github.com/jketterl/openwebrx/wiki/Manual-Package-installation-(including-digital-voice)). Once there is a new release, a normal installation will suffice.

You will also need to update `config_webrx.py`. Here is a sample SDR definition:
```python
sdrs = {
    "HL2": {
        "name": "Hermes-Lite 2",
        "type": "hpsdr",
        # if the following line is commented out, the connector will use the first radio it discovers
        # "remote": "192.168.1.123", # IP Address of radio
        "samp_rate": 192000,
        "rf_gain": "20",
        "profiles": {
            "40m": {
                "name": "40m",
                "center_freq": 7150000,
                "start_freq": 7150000,
                "start_mod": "lsb",
            },
            "bcb": {
                "name": "bcb",
                "center_freq": 630000,
                "start_freq": 580000,
                "start_mod": "am",
            },
            "20m": {
                "name": "20m",
                "center_freq": 14120000,
                "start_freq": 14100000,
                "start_mod": "usb",
            },
            "30m": {
                "name": "30m",
                "center_freq": 10125000,
                "start_freq": 10142000,
                "start_mod": "usb",
            },
            "80m": {
                "name": "80m",
                "center_freq": 3850000,
                "start_freq": 3870000,
                "start_mod": "lsb",
            },
        },
    },
}
```
# Limitations
* Only the original HPSDR Protocol 1 is supported.

# Tested Hardware
* [Hermes-Lite 2](https://github.com/softerhardware/Hermes-Lite2/wiki).
* [stemlab Red Pitaya 125-14](https://www.redpitaya.com/Catalog/p25/stemlab-125-14-sdr-kit?cat=a102) in [HPSDR mode](https://pavel-demin.github.io/red-pitaya-notes/sdr-transceiver-hpsdr/).

Feel free to create [issues](https://github.com/jancona/hpsdrconnector/issues) with reports of success or failure using other hardware. 
