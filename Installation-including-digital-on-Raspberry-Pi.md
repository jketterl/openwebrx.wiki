Install required packages:

```
sudo apt-get update &&\
sudo apt-get install git build-essential cmake sox libfftw3-dev python rtl-sdr netcat libitpp-dev libsndfile1-dev
```

Install csdr from source:

```
git clone https://github.com/simonyiszk/csdr.git
cd csdr
make
sudo make install
cd ..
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
git clone https://github.com/szechyjs/dsd.git
cd dsd
mkdir build
cd build
cmake ..
make
sudo make install
cd ../..
```