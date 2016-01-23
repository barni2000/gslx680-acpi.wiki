1. `git checkout dkms`
1. `sudo cp -R . /usr/src/gslx680-2.0.0`
1. `sudo dkms build -m gslx680 -v 2.0.0`
1. `sudo dkms install -m gslx680 -v 2.0.0`