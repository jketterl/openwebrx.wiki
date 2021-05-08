# Setup

To use a Microtelecom Perseus HF receiver, compile and install the libperseus-sdr:
```
sudo apt install libusb-1.0-0-dev
cd /tmp
wget https://github.com/Microtelecom/libperseus-sdr/releases/download/v0.8.2/libperseus_sdr-0.8.2.tar.gz
tar -zxvf libperseus_sdr-0.8.2.tar.gz
cd libperseus_sdr-0.8.2/
./configure
make
sudo make install
sudo ldconfig
perseustest
```

# Known issues

* WSJT-X decoding does not return any results even if signals are clearly visible.
  * This may be caused when the input level for the Perseus is pretty low (check the squelch level; anything < -100dB should be considered low). The SSB demodulator for the WSJT-X modes runs without any AGC, and the signal level is too low to be represented in the 16-bit wave files that are passed to the decoder (dynamic range for 16 bits should be about 98dB). The wave files do not contain any signals but only silence.
 