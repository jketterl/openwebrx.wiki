# Setup
Support for HPSDR receivers (including the [Hermes-Lite 2](https://github.com/softerhardware/Hermes-Lite2/wiki)) uses the HPSDR connector at https://github.com/jancona/hpsdrconnector

## Usage
Navigate to the OpenWebRX settings area, "SDR devices and profiles". Click "Add new device" and select the device type "HPSDR devices (Hermes / Hermes Lite 2 / Red Pitaya)" from the dropdown. Give it a name and click the "Apply and save" button.

Then create one or more profiles for the device. Be sure to specify a sample rate supported by the HPSDR device, i.e. one of 48000, 96000, 192000 or 384000.

## Installing the connector

The HPSDR connector is now installed automatically with OpenWebRX packages, so a separate installation isn't needed. For a manually installed OpenWebRX, see the [Manual installation](#manual-installation) section below. 

### Manual installation
 
There are now released binaries, so you no longer have to build from source. (If you wish to build from source see [the instructions](https://github.com/jancona/hpsdrconnector#building) in the Github README.)

1. Download the proper binary for your OS and architecture from the list below.
2. Rename the binary to `hpsdrconnector` and make it executable (`chmod +x hpsdrconnector`).
3. Place it in a directory in your `PATH` (e.g. `/usr/local/bin`).
4. Test your installation by running `hpsdrconnector -h`. You should see a usage message.

| Operating System | Executable Name |
| ---------------- | --------------- |
| Desktop Linux | [hpsdrconnector_linux_amd64](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector_linux_amd64) |
| Raspberry Pi (and other Arm) Linux | [hpsdrconnector_linux_arm](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector_linux_arm) |
| MacOS amd64 | [hpsdrconnector_macos_amd64](https://github.com/jancona/hpsdrconnector/releases/latest/download/hpsdrconnector_macos_amd64) |

# Limitations
* Only the original HPSDR Protocol 1 is supported.

# Tested Hardware
* [Hermes-Lite 2](https://github.com/softerhardware/Hermes-Lite2/wiki).
* [stemlab Red Pitaya 125-14](https://www.redpitaya.com/Catalog/p25/stemlab-125-14-sdr-kit?cat=a102) in [HPSDR mode](https://pavel-demin.github.io/red-pitaya-notes/sdr-transceiver-hpsdr/).

Feel free to create [issues](https://github.com/jancona/hpsdrconnector/issues) with reports of success or failure using other hardware. 
