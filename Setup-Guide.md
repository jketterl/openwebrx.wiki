Before you begin with the actual installation, please have a quick look at the [supported hardware page](https://github.com/jketterl/openwebrx/wiki/Supported-Hardware) to make sure you are good to go.

There are a few basic ways of setting up an OpenWebRX receiver which you can choose from. The instructions are different for each method, so please stick to your choice. Picking steps from other instructions will probably not work or improve your results.

When you are done with the basic installation, feel free to continue to the [TODO] configuration guide.

# Raspberry Pi SD card images

The most convenient way to set up a Raspberry Pi based system, all you need is a spare SD card. Major disadvantage: No update mechanism, you'll need to start from scratch.

You can browse the available images [here](https://s3.eu-central-1.amazonaws.com/de.dd5jfk.openwebrx/index.html)

# Package installation (WIP)

We are currently working on an official OpenWebRX package repository for the Debian operating System. There's also an experimental repository available which gives you access to the latest changes.

Limitations:
* Still work-in-progress
* Limited to Debian on x86_64, armv7l and aarch64

Please see the [repository homepage](https://repo.openwebrx.de/) for more instructions.

# Docker Images

If you are familiar with Docker, this may be the easiest way to go for you. Images are built automatically and published to the docker hub, but it's up to you to pull the latest version.

[Getting Started with docker](https://github.com/jketterl/openwebrx/wiki/Getting-Started-using-Docker)

# Manual setup

[Manual setup instructions](https://github.com/jketterl/openwebrx/wiki/Manual-Package-installation-(including-digital-voice))

[TODO] add some pro / contra discussion to all of the options above