Before we dive into the installation itself, here's the basic requirements you'll need to have to set up a receiver.

## Computer

Pretty much any recent machine that runs Linux should do. Many SBCs (Single Board Computers) will work as well, if they do have some decent amount of CPU power. OpenWebRX explicitly supports the Raspberry Pi, we even provide ready-to-go SD card images. The images do not support first-generation Raspberry Pis or the Raspberry Pi Zero, though.

The amount of computing power needed will be determined by various factors: amount of users, bandwidth to be displayed, which modes will typically be used and if background decoding will be enabled. A Raspberry Pi 4 will handle somewhere between 2 and 5 users, whereas an Intel Core i5 will easily handle 20 and more.

## Network / data line

In most cases, you'll want to make your receiver available to the public, or at least to a certain audience. You will need about 200kbps of bandwidth per active user on your receiver, or about double that if you intend to remove compression.

## SDR devices

The table below lists all currently supported SDR hardware, along with some additional information.
* The `type` string is the string that is to be used in the configuration. See also: https://github.com/jketterl/openwebrx/wiki/SDR-device-and-profile-configuration#type
* The "notes" column contains links to additional information about the device, its setup or sample configuration, if available
* The latter three columns indicate which devices are initially supported when installing with the respective method
  * :heavy_check_mark: Drivers are provided and the device should work right away
  * :pencil2: not included in default configuration, configuration needs to be edited
  * :hammer_and_wrench: Not all parts of the software are provided, but can be installed manually
  * :x: not available
* The symbols in the "Docker images" column are linked to the corresponding images on the Docker Hub

| Device                                                 | notes                                                                                                       | uses SoapySDR | since version |           | RPi images          | Packages                | Docker images                                                                  |
| ------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- | ------------- | ------------- | --------- | ------------------- | ----------------------- | -------------------------------------------------------------------------------|
| RTL-SDR USB sticks                                     | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/RTL-SDR-device-notes)                         | no            | 0.18.0        |           | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-rtlsdr)       |
| RTL-SDR USB sticks                                     |                                                                                                             | yes           | 0.18.0        | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-rtlsdr-soapy) |
| SDRPlay devices (RSP1, RSP2, RSPDuo, RSPDx)            | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/SDRPlay-device-notes)                         | yes           | 0.18.0        |           | :heavy_check_mark:  | :hammer_and_wrench:     | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-sdrplay)      |
| Airspy R2, Mini                                        | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/Airspy-R2-or-Mini-device-notes)               | yes           | 0.18.0        | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-airspy)       |
| Airspy HF+, Discovery                                  | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/Airspy-HF--and-Discovery-device-notes)        | yes           | 0.18.0        |           | :heavy_check_mark:  | :hammer_and_wrench:     | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-airspy)       |
| HackRF                                                 | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/HackRF-device-notes)                          | yes           | 0.18.0        | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-hackrf)       |
| LimeSDR devices                                        |                                                                                                             | yes           | 0.18.0        | :pencil2: | :heavy_check_mark:  | :hammer_and_wrench: [1] | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-limesdr)      |
| PlutoSDR                                               |                                                                                                             | yes           | 0.18.0        | :pencil2: | :heavy_check_mark:  | :hammer_and_wrench:     | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-plutosdr)     |
| FiFi SDR                                               | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/FiFi-SDR-device-notes)                        | no            | 0.18.0        | :pencil2: | :hammer_and_wrench: | :hammer_and_wrench:     | :x:                                                                            |
| SoapyRemote                                            |                                                                                                             | yes           | 0.18.0        | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-soapyremote)  |
| Perseus                                                | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/Perseus-HF-receiver-device-notes)             | no            | 0.19.0        | :pencil2: | :heavy_check_mark:  | :hammer_and_wrench:     | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-perseus)      |
| Ettus Research USRP                                    |                                                                                                             | yes           | 0.19.0        | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-uhd)          |
| [RadioBerry](https://github.com/pa3gsb/Radioberry-2.x) | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/Radioberry-device-notes)                      | yes           | 0.19.0        | :pencil2: | :heavy_check_mark:  | :hammer_and_wrench:     | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-radioberry)   |
| FunCube Dongle Pro+                                    |                                                                                                             | yes           | 0.20.0        | :pencil2: | :hammer_and_wrench: | :hammer_and_wrench:     | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-fcdpp)        |
| RTL-SDR devices via `rtl_tcp`                          |                                                                                                             | no            | 0.20.0        | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-rtltcp)       |
| HPSDR devices (Hermes / Hermes Lite 2 / Red Pitaya)    | [:page_facing_up:](https://github.com/jketterl/openwebrx/wiki/HPSDR-(including-Hermes-Lite-2)-device-notes) | no            | 1.0.0         | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-hpsdr)        |
| BBRF103 / RX666 / RX888 devices (libsddc)              |                                                                                                             | no            | 1.0.0         | :pencil2: | :hammer_and_wrench: | :hammer_and_wrench:     | :x:                                                                            |
| R&S devices using the EB200 or Ammos protocols         |                                                                                                             | no            | 1.0.0         | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-runds)        |
| BladeRF devices                                        |                                                                                                             | yes           | 1.2.0         | :pencil2: | :heavy_check_mark:  | :heavy_check_mark:      | [:heavy_check_mark:](https://hub.docker.com/r/jketterl/openwebrx-bladerf)      |

[1]: included but reported broken.

TODO: link in documentation on how to add others