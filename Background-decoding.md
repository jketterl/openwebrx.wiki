Since OpenWebRX is capable of decoding many digital signals, it is very much suitable to be used as an automatic reporting stations.

# Services

Right of the bench, your OpenWebRX is capable is able to decode all the WSJT-X modes, as well as Packet, but will only do so when a users is connected and actively listening to one of these modes. You can monitor the output on the built-in map, you should see colored squares for everything that outputs Maidenhead locators, and a pin or APRS symbol should show up for every service that produces a precise location.

The first step towards automatic monitoring is enabling "services". Services are decoders that will run automatically in the background, as soon as they detect that their respective frequencies are available on any of the SDRs. For example, if you enable the service for FT8, and you have a user select the 40m band, the service will automatically start decoding FT8 on 7.074 MHz, while the user can listen to any other frequency or mode on the band.

As soon as the user disconnects, the SDR will shut down, and the background decoder will stop decoding. If you wish to keep your receivers busy, you can set up a schedule for each one of them, that will not only make sure that the background decoders have something to do, they also allow you to specify which frequency range should be available to decoding during specific hours of the day.

The background decoders as well as the schedulers are designed in a way to not interfere with any user interaction of the receiver. A user requesting a specific profile will always take precedence over the scheduler selection. The decoders themselves use low scheduling priority, so that the user demodulation should still be possible, even if the CPU is saturated.

## Enabling services

There's two simple settings in your `config_webrx.py` that control background services (this is the default that comes with the project:

```
services_enabled = False
services_decoders = ["ft8", "ft4", "wspr", "packet"]
```

`services_enabled` controls whether or not background services are running at all. You should set it to `True` (uppercase `T` is necessary) if you want any background services to run.

`services_decoder` controls which modes should be automatically decoded when their frequencies are available. This is a list, you can put as many modes as you wish in there. Currently, the following values are supported: `ft8`, `ft4`, `wspr`, `jt64`, `jt9`, `packet`.

## Scheduler

The scheduler is an extra key in the SDR definition. This is best illustrated with an example (SDR specific configuration has been stripped from the example to focus on the scheduler config):

```
sdrs = {
    "airspy": {
        "name": "Airspy HF+",
        "type": "airspyhf_connector",
        ... other sdr options ...
        "profiles": {
            "20m": { ... removed for clarity ... },
            "40m": { ... removed for clarity ... },
            "80m": { ... removed for clarity ... },
        },
        "schedule": {
            "2100-0400": "80m",
            "0400-0900": "40m",
            "0900-1500": "20m",
            "1500-2100": "40m",
        },
    },
}
```

This SDR device has been set up to listen on the 80m profile from 9pm to 4am, on 20m from 9am to 3pm, and on 40m on the remaining slots inbetween.

You can have as many schedule items as you wish, you can even leave "idle" times inbetween in which the SDR is shut down (unless of course a user is using it). You can also set your receiver to be running on the same profile all day long if you set the scheduel item to `0000-0000`.

Please note: The schedule format is very specific. You can only specify start end end time in four digits each, separated by a `-`. You can not specify days, weekdays, or seconds.

# Reporting

Once your receiver is decoding any digital signals, you may as well share your spots with some networks so the transmitting station can find out about his range.

## pskreporter

You can automatically upload your spots to [pskreporter](https://pskreporter.info/). Before you enable it, make sure you have set the `receiver_gps` to the correct latitude and longitude of the receiver's location. It is included in all the spots and will lead to irritating displays if it is not set up correctly.

```
pskreporter_enabled = False
pskreporter_callsign = "N0CALL"
```

`pskreporter_enabled` tells the system whether or not to send the sports to the network. Set this to `True` (uppercase T) to share your spots.
`pskreporter_callsign` is the callsign of your station. This should be fairly straightforward if you're a ham, if you're not I suppose it's time to get creative. `N0CALL` is commonly used in such situations.

## APRS network

[APRS-IS](https://aprs.fi/)