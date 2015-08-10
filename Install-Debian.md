# Debian Installation Instructions
Getting PyTor working on Debian is quite simple. This was tested on Debian Wheezy using Python 2.7.3.

## Dependencies needed via apt-get
You will need to install the 'python-dev', 'libssl-dev', and 'python-pip' packages.  
```
sudo apt-get install python-dev libssl-dev python-pip
```

## Dependencies needed via pip
Currently the only dependency is the "pyOpenSSL" library, which when installed, will bring pyCrypto and such with it. You could install these via apt-get, but it is easier to do so via pip in my experience.  
```
sudo pip install -r requirements.txt
```

## Running PyTor
Please see the PyTor Usage Page **todo**

## Known Issues
**todo**

## Debian Versions Tested
**todo**

## Python Versions Tested
**todo**