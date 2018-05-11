# Welcome to the loppi wiki!
many of the examples in this repo rely on using Raspberry Pi's GPIO pins and the SPI software interface.

## Enable SPI Interface

The default Raspbian image disables SPI by default so before you can use it the interface must be enabled. This can be done using either of three methods. I’ll describe all methods but the first one is probably easier and quicker.
From the command line or Terminal window start by running the following command :

`sudo raspi-config`

If your Pi boots to the desktop you can either open a Terminal window and use Method 2 or use the graphical tool “Raspberry Pi Configuration”. This is found under Menu > Preferences > Raspberry Pi Configuration

Next you'll need to install the software bridge between SPI and Python3:

## Install Python SPI Wrapper

In order to read data from the SPI bus in Python we need some additional libraries. These may already be installed but you can check using :

`sudo apt-get install python3-spidev python-spidev`