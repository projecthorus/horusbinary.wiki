# FreeDV + Horus Binary Setup & Usage Instructions
**Mark Jessop 2018-06-23 <vk5qi@rfhead.net>**

This page contains preliminary documentation for installing, configuring, and using FreeDV and the horusbinary.py script within this repository to decode MFSK Telemetry from the Project Horus [binary telemetry payloads](https://github.com/darksidelemm/RS41HUP).

This documentation is a counterpart to that contained within the main [README.md](https://github.com/projecthorus/horusbinary), and is targeted at users that may be new to the FreeDV application.

## 1. Installation of FreeDV & Dependencies
## 1.1 Installation of FreeDV
The additions to FreeDV that allow decoding of the Horus Binary telemetry have only been in place since SVN revision 3709. At the time of writing this document, most released packages of FreeDV are older than this.

There are a few options to obtaining the latest version of FreeDV:
### Linux
Under Linux, your best bet is to compile FreeDV from source. There are good instructions on how to do this available here: https://svn.code.sf.net/p/freetel/code/freedv-dev/README.txt

### Windows
Under Windows, we have pre-built installers available:
* 32-Bit Windows: http://www.rowetel.com/downloads/freedv/FreeDV-1.3.0-devel-win32_svn3709.exe
* 64-Bit Windows: http://www.rowetel.com/downloads/freedv/FreeDV-1.3.0-devel-win64_svn3709.exe

### OSX
There are currently some bugs when running FreeDV under OSX which have not yet been resolved. Sorry :-(

## 1.2 - Horus Binary Uploader
While FreeDV will perform the demodulation of the MFSK telemetry, we still need to upload it to the [HabHub Balloon Tracker](http://tracker.habhub.org) for it to be useful. This function is currently performed by the `horusbinary.py` Python script, contained within this repository.

If your system already has Python, then you're most of the way to running this script! Otherwise, you will need to download a few things.

### Linux
Under Linux (Ubuntu/Debian) install the required packages using:
```
$ sudo apt-get install git python-numpy python-pyqtgraph python-crcmod python-requests python-pip
```
Under OSX, Macports or Homebrew should be able to provide the above packages.

If the python-pyqtgraph, python-crcmod and python-requests packages are not available via your package manager, you can try installing them via pip using `sudo pip install pyqtgraph crcmod requests`.

### Windows
_Note: There is a compiled (using 'pyinstaller') version of this script available as a zip file here: http://rfhead.net/horus/horusbinary_windows_20180623.zip
You can just un-zip this and run horusbinary.exe from within the directory (after modifying the config file - see below)_

Under Windows, the [Anaconda Python](https://www.anaconda.com/download/) distribution provides almost everything you need. Download and install the *Python 2.7* version of Anaconda. When installing make sure the 'Add Anaconda Python to system PATH' tickbox is checked, else the below commands will not work.

Once Anaconda is installed, grab the rest of the required dependencies by opening an *administrator* command prompt, and running:
```
> pip install crcmod python-dateutil
```

