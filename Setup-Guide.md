# Supported hardware

Before we dive into the installation itself, here's the basic requirements you'll need to have to set up a receiver.

## Computer

Pretty much any recent machine that runs Linux should do. Many SBCs (Single Board Computers) will work as well, if they do have some decent amount of CPU power. OpenWebRX explicitly supports the Raspberry Pi, we even provide ready-to-go SD card images, see below.

## SDR devices

* RTL-SDR USB Sticks
* SDRPlay devices (RSP1, RSP2, RSPDuo)
* Airspy devices (R2, Mini, HF+, Discovery)
* HackRF
* LimeSDR devices
* PlutoSDR
* FiFi SDR

TODO: link in documentation on how to add others

## Network / data line

In most cases, you'll want to make your receiver available to the public, or at least to a certain audience. You will need about 200kbps of bandwidth per active user on your receiver, or about double that if you intend to remove compression.