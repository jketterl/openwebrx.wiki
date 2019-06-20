This is a quick rundown of the packages (including optional ones) that openwebrx works with. The base system used for these instructions was a Raspberry Pi running Raspbian, and the instructions should translate well to most Debian-based distributions.

# Install required packages:

Distribution packages:

```
sudo apt-get update &&\
sudo apt-get install git build-essential cmake libfftw3-dev python rtl-sdr netcat libitpp-dev libsndfile1-dev
```

Install csdr from source:

```
git clone https://github.com/simonyiszk/csdr.git
cd csdr
make
sudo make install
cd ..
```

# Install optional packages for digital voice:

Distribution packages:

```
sudo apt-get install sox
```

Install mbelib from source:

```
git clone https://github.com/szechyjs/mbelib.git
cd mbelib
mkdir build
cd build
cmake ..
make
sudo make install
cd ../..
```

Install digiham from source:

```
git clone https://github.com/jketterl/digiham.git
cd digiham
mkdir build
cd build
cmake ..
make
sudo make install
cd ../..
```

Install dsd from source:

```
git clone https://github.com/f4exb/dsd
cd dsd
mkdir build
cd build
cmake ..
make
sudo make install
cd ../..
```