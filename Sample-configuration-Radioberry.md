Hereby a sample configuration for the Radioberry. 


```
   "radioberry": {
        "name": "Radioberry",
        "type": "radioberry",
        "ppm": 0,
        "iqswap": "true",
        "antenna": "Antenna A",
        "profiles": {
            "40m": {
                "name": "40m",
                "center_freq": 7065000,
                "rf_gain": 19,
                "samp_rate": 48000,
                "start_freq": 7070000,
                "start_mod": "lsb",
            },
            "80m": {
                "name": "80m",
                "center_freq": 3565000,
                "rf_gain": 19,
                "samp_rate": 48000,
                "start_freq": 3570000,
                "start_mod": "lsb",
            },
        },
    },

```

The radioberry supports currently only 48K sampling rate, using a SOAPY implementation.

More information can be found at : https://github.com/pa3gsb/Radioberry-2.x
