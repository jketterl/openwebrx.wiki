`sdrs = {`
    `"hackrf": {`
        `"name": "Hack RF",`
        `"type": "hackrf",`
        `"ppm": 0,`
        `# you can change this if you use an upconverter. formula is:`
        `# center_freq + lfo_offset = actual frequency on the sdr`
        `# "lfo_offset": 0,`
        `"profiles": {`
`#            "70cm": {`
`#                "name": "70cm Relais",`
`#                "center_freq": 438800000,`
`#                "rf_gain": 30,`
`#                "samp_rate": 2400000,`
`#                "start_freq": 439275000,`
`#                "start_mod": "nfm",`
`#            },`
`#            "70cm2": {`
`#                "name": "70cm Relais2",`
`#                "center_freq": 435800000,`
`#                "rf_gain": 30,`
`#                "samp_rate": 100400000,`
`#                "start_freq": 430000000,`
`#                "start_mod": "nfm",`
`#            },`
`#            "2m": {`
`#                "name": "2m komplett",`
`#                "center_freq": 145000000,`
`#                "rf_gain": 30,`
`#                "samp_rate": 2400000,`
`#                "start_freq": 145725000,`
`#                "start_mod": "nfm",`
`#            },`
`#            "6m": {`
`#                "name": "6m komplett",`
`#                "center_freq": 50500000,`
`#                "rf_gain": 30,`
`#                "samp_rate": 2400000,`
`#                "start_freq": 50000000,`
`#                "start_mod": "nfm",`
`#            },`
            `"10m_unten": {`
                `"name": "10m unten",`
                `"center_freq": 28500000,`
                `"samp_rate": 384000,`
                `"start_freq": 28000000,`
                `"start_mod": "usb",`
            `},`
            `"10m_oben": {`
                `"name": "10m oben",`
                `"center_freq": 29000000,`
                `"samp_rate" : 2000000,`
                `"start_freq": 28000000,`
                `"start_mod": "usb",`
                `},`
            `"12m": {`
                `"name": "12m",`
                `"center_freq": 24950000,`
                `"samp_rate": 384000,`
                `"start_freq": 24890000,`
                `"start_mod": "usb",`
            `},`
            `"15m": {`
                `"name": "15m",`
                `"center_freq": 21250000,`
                `"samp_rate": 384000,`
                `"start_freq": 21000000,`
                `"start_mod": "usb",`
            `},`
            `"17m": {`
                `"name": "17m",`
                `"center_freq": 18090000,`
                `"samp_rate": 384000,`
                `"start_freq": 18068000,`
                `"start_mod": "usb",`
            `},`
            `"20m": {`
                `"name": "20m",`
                `"center_freq": 14150000,`
                `"samp_rate": 384000,`
                `"start_freq": 14070000,`
                `"start_mod": "usb",`
            `},`
            `"30m": {`
                `"name": "30m",`
                `"center_freq": 10125000,`
                `"samp_rate": 192000,`
                `"start_freq": 10142000,`
                `"start_mod": "usb",`
            `},`
            `"40m": {`
                `"name": "40m",`
                `"center_freq": 7100000,`
                `"samp_rate": 256000,`
                `"start_freq": 7070000,`
                `"start_mod": "lsb",`
            `},`
            `"60m": {`
                `"name": "60m",`
                `"center_freq": 5350000,`
                `"samp_rate": 256000,`
                `"start_freq": 5353000,`
                `"start_mod": "lsb",`
            `},`
            `"80m": {`
                `"name": "80m",`
                `"center_freq": 3650000,`
                `"samp_rate": 384000,`
                `"start_freq": 3570000,`
                `"start_mod": "lsb",`
            `},`
            `"160m": {`
                `"name": "160m",`
                `"center_freq": 1900000,`
                `"samp_rate": 384000,`
                `"start_freq": 1800000,`
                `"start_mod": "lsb",`
           `},`
        `},`
    `},`
`}`