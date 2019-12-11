This is a sample configuration for the basic usage with an Airspy R2 or Mini.

If you are using a SpyVerter, you should consider enabling the Bias-Tee supply and LFO offset by activating the corresponding lines.

```
sdrs = {
    "airspy": {
        "name": "Airspy + Spyverter",
        "type": "airspy_connector",
        "ppm": 0,
        #"bias_tee": True,
        #"lfo_offset": 120000000,
        "profiles": {
            "20m": {
                "name": "20m",
                "center_freq": 14150000,
                "rf_gain": 30,
                "samp_rate": 2500000,
                "start_freq": 14070000,
                "start_mod": "usb",
            },
            "30m": {
                "name": "30m",
                "center_freq": 10125000,
                "rf_gain": 30,
                "samp_rate": 2500000,
                "start_freq": 10142000,
                "start_mod": "usb",
            },
            "40m": {
                "name": "40m",
                "center_freq": 7100000,
                "rf_gain": 30,
                "samp_rate": 2500000,
                "start_freq": 7070000,
                "start_mod": "usb",
            },
            "80m": {
                "name": "80m",
                "center_freq": 3650000,
                "rf_gain": 30,
                "samp_rate": 2500000,
                "start_freq": 3570000,
                "start_mod": "usb",
            },
            "49m": {
                "name": "49m Broadcast",
                "center_freq": 6000000,
                "rf_gain": 30,
                "samp_rate": 2500000,
                "start_freq": 6070000,
                "start_mod": "am",
            },
        },
    },
},
```