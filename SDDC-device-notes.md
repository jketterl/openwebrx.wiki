# General

To use SDDC devices (RX666, RX888, HF103, etc.) with OpenWebRX, you can either use libsddc (not recommended) or SoapySDDC (recommended). 

# libsddc

There are two versions of libsddc: [the older one](https://github.com/fventuri/libsddc) is not fully functional, and is unmaintained, while [the newer version](https://github.com/ik1xpv/ExtIO_sddc) is still maintained. 

However, the [sddc_connector](https://github.com/jketterl/sddc_connector) in OpenWebRX currently only works with the older, unmaintained version of libsddc, which is why it is not recommended for use at this time.

Running libsddc requires an NVIDIA GPU.

# SoapySDDC

SoapySDDC relies entirely on the CPU. 

To run SoapySDDC effectively, a reasonably powerful CPU is required. Embedded devices, such as the Raspberry Pi, typically do not have enough processing power to handle SoapySDDC properly.

To use SDDC devices with SoapySDDC, compile and install the SoapySDDC:
```sh
sudo apt install libusb-1.0-0-dev libfftw3-dev libsoapysdr-dev git cmake
git clone https://github.com/ik1xpv/ExtIO_sddc.git
cd ExtIO_sddc
cmake -B build -DCMAKE_INSTALL_PREFIX=/usr
cmake --build build --config Release
sudo make -C build install
```

You may also need to adjust the device permissions to ensure that the `openwebrx` user has access. 
To do this, create a file named `/etc/udev/rules.d/99-sddc.rules` with the following content:
```
SUBSYSTEM=="usb",ENV{DEVTYPE}=="usb_device",ATTRS{idVendor}=="04b4",ATTRS{idProduct}=="00f1",MODE:="0666"
SUBSYSTEM=="usb",ENV{DEVTYPE}=="usb_device",ATTRS{idVendor}=="04b4",ATTRS{idProduct}=="00f3",MODE:="0666"
```

After the installation, you should be able to see your device using `SoapySDRUtil --probe`.

Currently, SoapySDDC is still quite buggy on Linux, and occasional crashes are to be expected.