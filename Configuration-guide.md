Once you have successfully set up your receiver, you will probably want to configure it to your specific needs and purposes. This guide should help you getting started.

# What's in the box?

In order to get most people started quickly, the default configuration already includes a set of common SDRs and profiles that cover some amateur radio bands.

* RTL-SDR USB Stick with profiles for VHF and UHF (2m / 70cm)
* Airspy HF with shortwave profiles (20m / 30m / 40m / 80m)
* SDRPlay with shortwave profiles (20m / 30m / 40m / 80m)

It's best to think of this as an example. There's no need to stick to this configuration.

# Where is the configuration located?

Depending on your installation, the configuration files will be located in one of the following location:
* `/etc/openwebrx` (this is the default location when installing from packages, on the RasPi images, and also works on manual installs)
* stored on a docker volume (if you followed the instructions here, it should be `/var/lib/docker/volumes/openwebrx-config/_data`)
* in your checkout directory (manual installation; only if you didn't create config in `/etc/openwebrx`)

There's three configuration files:
* `config_webrx.py` is the central configuration file that contains most of the receiver settings
* `bookmarks.json` contains the bookmarks (see the [bookmarks documentation](https://github.com/jketterl/openwebrx/wiki/How-the-bookmarks-work) for details)
* `bands.json` contains the bandplan with amateur radio bands and frequencies

Please note that not all configuration files are necessarily in the same location.

# Setting up the basics

There's some basic configuration keys that will describe your receiver to users that visit it. It's recommended to set these if you share your receiver publicly. Also, some of these configs will be used later on.

* `receiver_name`: A commonly used name for your receiver or receiver location.
* `receiver_location`: Some verbal description of your receiver location (e.g. city, country, ...)
* `receiver_asl`: The height of your receivers' antenna above sea level.
* `receiver_admin`: The E-Mail where your users can contact you.
* `receiver_gps`: The exact location of the receiver (yes, this gets sent to the client. If you want to keep your receiver location a secret, do not fill this out. This will however impose limitations on other features.)
* `photo_title`: A short title for the receiver photo, if you set any.
* `photo_desc`: Verbose description of the receiver and its location. This can span multiple lines, it is initially displayed when the website is loaded, but will disappear automatically.

# Setting up SDR devices and profiles

Please see [SDR device and profile configuration](https://github.com/jketterl/openwebrx/wiki/SDR-device-and-profile-configuration).

# Setting up bookmarks

Please see the [bookmarks documentation](https://github.com/jketterl/openwebrx/wiki/How-the-bookmarks-work).

# Other available options

If your receiver has some CPU to spare, you may be interested in activating [background decoding and spotting](https://github.com/jketterl/openwebrx/wiki/Background-decoding).