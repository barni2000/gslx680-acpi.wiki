* git checkout dkms
* sudo cp -R . /usr/src/gslx680-2.0.0
* sudo dkms build -m gslx680 -v 2.0.0
* sudo dkms install -m gslx680 -v 2.0.0