Before we dive into the installation itself, here's the basic requirements you'll need to have to set up a receiver.

## Computer

Pretty much any recent machine that runs Linux should do. Many SBCs (Single Board Computers) will work as well, if they do have some decent amount of CPU power. OpenWebRX explicitly supports the Raspberry Pi, we even provide ready-to-go SD card images. The images do not support first-generation Raspberry Pis or the Raspberry Pi Zero, though.

The amount of computing power needed will be determined by various factors: amount of users, bandwidth to be displayed, which modes will typically be used and if background decoding will be enabled. A Raspberry Pi 4 will handle somewhere between 2 and 5 users, whereas an Intel Core i5 will easily handle 20 and more.

## SDR devices

* RTL-SDR USB Sticks
* SDRPlay devices (RSP1, RSP2, RSPDuo)
* Airspy devices (R2, Mini, HF+, Discovery)
* HackRF
* LimeSDR devices
* PlutoSDR
* FiFi SDR

TODO: Expand documentation with types and information about when they were added

TODO: link in documentation on how to add others

## Network / data line

In most cases, you'll want to make your receiver available to the public, or at least to a certain audience. You will need about 200kbps of bandwidth per active user on your receiver, or about double that if you intend to remove compression.