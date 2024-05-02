# Driver installation

To make your HackRF available to OpenWebRX, you need to install [soapy_connector](https://github.com/jketterl/owrx_connector) and [soapy_hackrf](https://github.com/pothosware/SoapyHackRF/).

NOTE: These libraries come pre-installed with the OpenWebRX Raspberry Pi images and the Docker images, so if you're running those, you are already good to go.

After the installation, you should be able to see your device using `SoapySDRUtil --probe`.
