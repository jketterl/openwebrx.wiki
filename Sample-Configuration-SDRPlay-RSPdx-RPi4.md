## Raspberry Pi 4b 4gB Specifications
- Branded Raspberry Pi USB-C AC Adaptor 5.1V 3.0A ***Important***
- Headless Install of Raspbian Buster Lite
- Version: February 2020
- Release date:2020-02-13
- Kernel version:4.19

## SDRPlay SoapySDR Install
Headless from Mac (bobbysmith@mbp16 ~ %) to RPi4 (pi@radical:~ $)

#### install SDRPlay API
- download latest [RPi API SDRplay_RSP_API-ARM32-3.07.2.run](http://www.sdrplay.com/arm32dl.php)
- unplug RSPdx
- drop SDRPlay API into ~ directory
```bash  
bobbysmith@mbp16 ~ % scp SDRplay_RSP_API-ARM32-3.07.2.run pi@192.168.1.3:~
pi@radical:~ $ sudo chmod +x SDRplay_RSP_API-ARM32-3.07.2.run
pi@radical:~ $ ​./SDRplay_RSP_API-ARM32-3.07.2.run
pi@radical:~ $ sudo reboot                                          # reboot
pi@radical:~ $ lsusb                                                # plug-in RSPdx to USB 2.0 & check RSPdx seen 
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 003: ID 1df7:3030
Bus 001 Device 002: ID 2109:3431 VIA Labs, Inc. Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub
```
- Shows device (1df7) and product (3030) but no labels *** bug with "no bearing on how the API works" (SDRPlay tech support 5/4/20)***

#### build/install **SoapySDR**
```bash  
pi@radical:~ $ cd ~/Dev
pi@radical:~/Dev $ sudo rm -rf SoapySDR                             # remove build directory if 2nd time through
pi@radical:~/Dev $ git clone https://github.com/pothosware/SoapySDR.git
pi@radical:~/Dev $ cd SoapySDR
pi@radical:~/Dev/SoapySDR $ mkdir build
pi@radical:~/Dev/SoapySDR $ cd build
pi@radical:~/Dev/SoapySDR/build $ cmake ..
[100%] Linking CXX shared module _SoapySDR.so
[100%] Built target _SoapySDR3
pi@radical:~/Dev/SoapySDR/build $ make
pi@radical:~/Dev/SoapySDR/build $ sudo make install
pi@radical:~/Dev/SoapySDR/build $ sudo ldconfig                     # no feedback
pi@radical:~/Dev/SoapySDR/build $ sudo reboot
```

#### build/install **SoapySDRPlay**  
```bash  
pi@radical:~ $ cd ~/Dev
pi@radical:~ $ sudo rm -rf SoapySDRPlay                             # remove build directory if 2nd time through
pi@radical:~ $ git clone https://github.com/SDRplay/SoapySDRPlay    # per SDRPlay tech support 5/4/20
Cloning into 'SoapySDRPlay'...
remote: Enumerating objects: 34, done.
remote: Counting objects: 100% (34/34), done.
remote: Compressing objects: 100% (23/23), done.
remote: Total 34 (delta 17), reused 27 (delta 10), pack-reused 0
Unpacking objects: 100% (34/34), done.
pi@radical:~/Dev $ cd SoapySDRPlay
pi@radical:~/Dev/SoapySDRPlay $ mkdir build
pi@radical:~/Dev/SoapySDRPlay $ cd build
pi@radical:~/Dev/SoapySDRPlay/build $ cmake ..
-- Configuring done
-- Generating done
-- Build files have been written to: /home/pi/Dev/SoapySDRPlay/build
pi@radical:~/Dev/SoapySDRPlay/build $ make
[100%] Built target sdrPlaySupport
pi@radical:~/Dev/SoapySDRPlay/build $ sudo make install
-- Install configuration: "Release"
-- Installing: /usr/local/lib/SoapySDR/modules0.8/libsdrPlaySupport.so
-- Set runtime path of "/usr/local/lib/SoapySDR/modules0.8/libsdrPlaySupport.so" to ""
pi@radical:~/Dev/SoapySDRPlay/build $ sudo ldconfig                 # no feedback
pi@radical:~/Dev/SoapySDRPlay/build $ sudo reboot
```

#### verify  
```bash  
pi@radical:~ $ sudo SoapySDRUtil --info
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################
Lib Version: v0.8.0-gf722f9ce
API Version: v0.8.0
ABI Version: v0.8
Install root: /usr/local
Search path:  /usr/local/lib/SoapySDR/modules0.8
Module found: /usr/local/lib/SoapySDR/modules0.8/libremoteSupport.so  (0.5.2-6d9bd82)
Module found: /usr/local/lib/SoapySDR/modules0.8/librtlsdrSupport.so  (0.3.1-8ba18f1)
Module found: /usr/local/lib/SoapySDR/modules0.8/libsdrPlaySupport.so (0.3.0-14ec39e)
Available factories... remote, rtlsdr, sdrplay
Available converters...
 -  CF32 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS16 -> [CF32, CS16, CS8, CU16, CU8]
 -  CS32 -> [CS32]
 -   CS8 -> [CF32, CS16, CS8, CU16, CU8]
 -  CU16 -> [CF32, CS16, CS8]
 -   CU8 -> [CF32, CS16, CS8]
 -   F32 -> [F32, S16, S8, U16, U8]
 -   S16 -> [F32, S16, S8, U16, U8]
 -   S32 -> [S32]
 -    S8 -> [F32, S16, S8, U16, U8]
 -   U16 -> [F32, S16, S8]
 -    U8 -> [F32, S16, S8]

pi@radical:~ $ sudo SoapySDRUtil --find="driver=sdrplay"
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################
Found device 0
  driver = sdrplay
  label = SDRplay Dev0 RSPdx 2001041C42

pi@radical:~ $ SoapySDRUtil --probe=sdrplay
######################################################
##     Soapy SDR -- the SDR abstraction library     ##
######################################################

Probe device sdrplay
[INFO] devIdx: 0
[INFO] hwVer: 4

----------------------------------------------------
-- Device identification
----------------------------------------------------
  driver=SDRplay
  hardware=2001041C42
  sdrplay_api_api_version=0.000000
  sdrplay_api_hw_version=4

----------------------------------------------------
-- Peripheral summary
----------------------------------------------------
  Channels: 1 Rx, 0 Tx
  Timestamps: NO
  Other Settings:
     * RF Gain Select - RF Gain Select
       [key=rfgain_sel, default=4, type=string, options=(0, 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20, 21, 22, 23, 24, 25, 26, 27)]
     * IQ Correction - IQ Correction Control
       [key=iqcorr_ctrl, default=true, type=bool]
     * AGC Setpoint - AGC Setpoint (dBfs)
       [key=agc_setpoint, default=-30, type=int, range=[-60, 0]]
     * BiasT Enable - BiasT Control
       [key=biasT_ctrl, default=true, type=bool]
     * RfNotch Enable - RF Notch Filter Control
       [key=rfnotch_ctrl, default=true, type=bool]
     * DabNotch Enable - DAB Notch Filter Control
       [key=dabnotch_ctrl, default=true, type=bool]

----------------------------------------------------
-- RX Channel 0
----------------------------------------------------
  Full-duplex: NO
  Supports AGC: YES
  Stream formats: CS16, CF32
  Native format: CS16 [full-scale=32767]
  Antennas: Antenna A, Antenna B, Antenna C
  Corrections: DC removal
  Full gain range: [0, 66] dB
    IFGR gain range: [20, 59] dB
    RFGR gain range: [0, 27] dB
  Full freq range: [0.001, 2000] MHz
    RF freq range: [0.001, 2000] MHz
    CORR freq range:  MHz
  Sample rates: 0.0625, 0.125, 0.25, 0.5, 1, 6, 7, 8, 9, 10 MSps
  Filter bandwidths: 0.2, 0.3, 0.6, 1.536, 5, 6, 7, 8 MHz
```
