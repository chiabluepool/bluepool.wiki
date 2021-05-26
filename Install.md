# Install: 
Before installing got to https://www.bluepool.ui and create an account.

## macOS

macOS Mojave (10.14.x) or newer is required.

Install the macOS .dmg installer - Bluepool MacOS

You can now proceed to the Quick Start Guide

To build a development version, make sure brew is available before starting the setup and that python 3.7 or newer is installed.
```
git clone https://github.com/chiabluepool/bluepool.git
cd bluepool

sh install.sh
. ./activate
chia init

sh install-gui.sh

cd bluepool_ui
npm run electron &
```


## Ubuntu/Debian


Follow below install instructions for Ubuntu 20.04 LTS. If you are installing on Ubuntu 18.04 LTS you should use Python 3.7 instead:
```
sudo apt-get install python3.7-venv python3.7-distutils python3.7-dev git lsb-release -y

sudo apt-get update
sudo apt-get upgrade -y

# Install Git
sudo apt install git -y

# Checkout the source and install
git clone https://github.com/chiabluepool/bluepool.git --recurse-submodules
cd bluepool

sh install.sh

. ./activate
chia init
# The GUI requires you have Ubuntu Desktop or a similar windowing system installed.
# You can not install and run the GUI as root

sh install-gui.sh

cd bluepool_ui
npm run electron &
```