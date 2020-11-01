# Driver installation

To make your Airspy HF+ or Discovery available to OpenWebRX, you need to install [libairspyhf](https://github.com/airspy/airspyhf) and [SoapyAirspyHF](https://github.com/pothosware/SoapyAirspyHF). Since these libraries only come as source distributions, they need to be compiled manually.

NOTE: These libraries come pre-installed with the OpenWebRX Raspberry Pi images and the Docker images, so if you're running those, you are already good to go.

NOTE: these instructions have been written for Debian. If you are using a different Linux distribution, you will need to substitute the `apt-get install` lines with the corresponding package manager instructions of your distribution.

## libairspyhf

```
sudo apt-get install git libusb-1.0-0-dev cmake make gcc g++ pkg-config libsoapysdr-dev soapysdr-tools
git clone https://github.com/airspy/airspyhf.git
cd airspyhf
mkdir build
cd build
cmake -DINSTALL_UDEV_RULES=ON ..
make
sudo make install
cd ../..
sudo ldconfig
```

## SoapyAirspyHF

```
git clone https://github.com/pothosware/SoapyAirspyHF.git
cd SoapyAirspyHF
mkdir build
cd build
cmake ..
make
sudo make install
cd ../..
```

After the installation, you should be able to see your device using `SoapySDRUtil --probe`.

# Sample configuration

Only the `sdrs` section is shown. Please keep the remaining parts of your configuration intact.
Use `"rf_gain": "auto"` for agc.

```
sdrs = {
    "airspydiscovery": {
        "name": "Airspy HF+ Discovery",
        "type": "airspyhf",
        "rf_gain": 10,
        "ppm": 0,
        "profiles": {
            "20m": {
                "name": "20m",
                "center_freq": 14150000,
                "samp_rate": 768000,
                "start_freq": 14070000,
                "start_mod": "usb",
            },
            "30m": {
                "name": "30m",
                "center_freq": 10125000,
                "samp_rate": 192000,
                "start_freq": 10142000,
                "start_mod": "usb",
            },
            "40m": {
                "name": "40m",
                "center_freq": 7100000,
                "samp_rate": 256000,
                "start_freq": 7070000,
                "start_mod": "usb",
            },
            "80m": {
                "name": "80m",
                "center_freq": 3650000,
                "samp_rate": 768000,
                "start_freq": 3570000,
                "start_mod": "usb",
            },
            "49m": {
                "name": "49m Broadcast",
                "center_freq": 6000000,
                "samp_rate": 768000,
                "start_freq": 6070000,
                "start_mod": "am",
            },
        },
    },
}
```