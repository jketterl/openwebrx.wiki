This is a list of commonly occuring problems and questions, in no specific order.

### No audio on specific clients, receiver starts to behave odd as soon as specific clients connects

Please check which version of csdr you installed. One of the most common problems is the missing `deemphasis_nfm_ff` filter for 12kHz audio, which comes into play if your client runs 48kHz audio (or other multiples of 12kHz, other reported cases were using 192kHz).

Please install [my modified version of csdr](https://github.com/jketterl/csdr) to get rid of the error.