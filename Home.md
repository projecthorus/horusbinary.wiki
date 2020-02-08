# Project Horus's MFSK Binary Telemetry System

## What is it?
This repository contains a demodulator and helper scripts for the 'Horus Binary' Multiple-Frequency-Shift-Keying (MFSK) modem, which was specifically designed to provide high reliability telemetry from High-Altitude Balloon (HAB) payloads. 

[Project Horus](https://www.areg.org.au/archives/category/activities/project-horus) HAB flights use this modem as their primary tracking telemetry, usually transmitting on 434.660 MHz.

The FSK demodulator that forms the core of this modem was developed by [David Rowe](http://rowetel.com) as part of the [codec2](https://github.com/drowe67/codec2) project. This modem has also been integrated into David's [FreeDV](https://freedv.org/) application as of version 1.4. 

Along with the modem are some helper scripts written by [Mark Jessop](https://rfhead.net), which decode the binary data, and upload telemetry to the [Habitat](http://habitat.habhub.org/) HAB tracking database, for display on the [HabHub Tracker](https://tracker.habhub.org/) map.

## Why use it?
A HAB telemetry payload transmitting Horus Binary format telemetry can provide position updates approximately every 3 seconds. Using just 10mW transmit power on the 434 MHz [ISM](https://en.wikipedia.org/wiki/ISM_band)/[LIPD](https://www.acma.gov.au/licences/low-interference-potential-devices-lipd-class-licence)/70cm band, this modem can offer ~7dB improved demodulation performance compared to [RTTY](https://en.wikipedia.org/wiki/Radioteletype) running at the same baud rate. There is some further information on the modem performance [available here](https://www.rowetel.com/?p=5906).

This means potentially longer decoding range, both in the air, and on the ground. The modem uses rate r=1/2 [Reed-Solomon](https://en.wikipedia.org/wiki/Reed%E2%80%93Solomon_error_correction) forward-error correction, so you'll have far less issues with failed packet decodes.

The ye-olde RTTY transmitters used by many high-altitude balloon flights encode telemetry as ASCII text. This is very wasteful compared to just sending data as raw binary types. RTTY also uses [RS232](https://en.wikipedia.org/wiki/RS-232) framing, which means even more overhead. Horus Binary uses a binary packet format, which gets the basic tracking data across in just 22 bytes. Some information on the packet and framing format is [available here](https://github.com/projecthorus/horusbinary/wiki/2.1---Modem-Details).

The current Horus Binary modem uses ~1kHz of bandwidth, so can be received using conventional single-sideband receivers, just like you would do with a RTTY payload. Software-Defined Radio receivers can also be used.

## How do I receive it?
So, you want to receive telemetry from someone's high-altitude balloon flight, or set up to receive telemetry from your own payload?

First up, you will need some kind of receiver for whatever frequency the telemetry is being transmitted on. Usually this is within the 434 MHz ISM/LIPD/70cm band, but could be different. 
You need a receiver capable of receiving [Single-Sideband](https://en.wikipedia.org/wiki/Single-sideband_modulation), in particular the 'upper' sideband ('USB' - no, not that [USB](https://en.wikipedia.org/wiki/Universal_serial_bus)). 
This could be a conventional amateur radio transceiver (think IC-7000, IC-706, FT-817, the list goes on and on...), or a scanner (Icom IC-R10, Yupiteru MVT-7100, etc...).

You can also use software-defined radio receivers, such as the ubiquitous [RTL-SDR](https://www.rtl-sdr.com/buy-rtl-sdr-dvb-t-dongles/) (amongst others), along with software such as [SDR-Console](https://www.sdr-radio.com/console), [SDR#](https://airspy.com/download/), or [GQRX](http://gqrx.dk/).

### Windows
Running Windows? It's easiest to demodulate telemetry using the FreeDV GUI. [Use this setup guide.](https://github.com/projecthorus/horusbinary/wiki/1.1---RX-Guide-Using-FreeDV)

### Linux / OSX
The FreeDV guide linked above is also applicable to Linux & OSX. 

However, if you want to receive using a SDR, then follow the [GQRX reception guide](https://github.com/projecthorus/horusbinary/wiki/1.2---RX-Guide-using-GQRX-(Linux-OSX)).

### Raspberry Pi 'Headless' Setup
It's also possible to make a 'headless' (no screen) receiver using a RTL-SDR and a Raspberry Pi (or some other small Linux machine). 

## How do I transmit it?
Currently the 'reference platform' for Horus Binary telemetry transmission is the Vaisala RS41 radiosonde. Using [radiosonde_auto_rx](https://github.com/projecthorus/radiosonde_auto_rx) we track and recover these radiosonde and reprogram them with [our own open source firmware](https://github.com/darksidelemm/RS41HUP), which generates the Horus Binary modulation. 
These radiosondes are launched in many places around the world, so go hunting and get your own free balloon tracker!

**If you are going to fly your own payload using Horus Binary, you must get a payload ID allocated for your use. This can be done by submitting an issue or a pull request to this repository, or e-mailing me at vk5qi (at) rfhead.net**

There is also some older code targeting an ATMega328 + Radiometrix MTX2 [available here](https://github.com/darksidelemm/uAvaNutBinary/tree/master/uAvaNutBinary), however this code has not been used in a long time. 

I intend to produce implementations for other common transmitters, such as the RFM98W, which should also be capable of much higher order MFSK modulations, improving performance even more!

## Contacts
* [Mark Jessop](https://github.com/darksidelemm) - vk5qi@rfhead.net
* [David Rowe](https://rowetel.com) - david@rowetel.com



## Hardware Requirements
Both the RTTY and MFSK modes are narrow bandwidth, and can be received using a regular single-sideband (SSB) radio receiver. This could be a 'traditional' receiver (like a Icom IC-7000, Yaesu FT-817 to name but a few), or a software-defined radio receiver. The point is we need to receive the on-air signal (we usually transmit on 70cm) with an Upper-Sideband (USB) demodulator, and then get that audio into your computer.

If you are using a traditional receiver, you'll likely either have some kind of audio interface for it, or will be able to connect an audio cable between it and your computer's sound card. Easy!

With a RTLSDR, you will need to use software like [GQRX](http://gqrx.dk/) (Linux/OSX), [SDR#](https://airspy.com/download/), or [SDR Console](http://www.sdr-radio.com/) to perform the USB demodulation. You'll then need some kind of loop-back audio interface to present that audio as a virtual sound card. This can be done using:
* Linux - via the snd-aloop module. Some information on this is [here](https://blog.getreu.net/_downloads/snd-aloop-device.pdf).
* OSX - Using the [SoundFlower](https://github.com/mattingalls/Soundflower) application.
* Windows - Use [VBCable](http://vb-audio.pagesperso-orange.fr/Cable/index.htm)

You're also going to need some sort of antenna to receive the signal from the balloon payload, but I figure that's a bit out of scope for this readme!

## Software Dependencies
To be able to use the horusbinary.py Python script, you will need a Python interpreter and a few libraries.

### Linux / OSX
Under Linux (Ubuntu/Debian) install the required packages using:
```
$ sudo apt-get install git python-crcmod python-requests python-pip sox bc
```
Under OSX, Macports or Homebrew should be able to provide the above packages.

If the python-crcmod and python-requests packages are not available via your package manager, you can try installing them via pip using `sudo pip install crcmod requests`.

### Windows
Under Windows, the [Anaconda Python](https://www.anaconda.com/download/) distribution provides almost everything you need. Download and install the latest version of Anaconda. When installing make sure the 'Add Anaconda Python to system PATH' tickbox is checked, else the below commands will not work.

Once Anaconda is installed, grab the rest of the required dependencies by opening an *administrator* command prompt, and running:
```
> pip install crcmod
```

You may wish to set the python interpreter (which should be located at C:\ProgramData\Anaconda3\python.exe) as the default program to open .py files.


## Downloading this Repository
You can either clone this repository using git:
```
$ git clone https://github.com/projecthorus/horusbinary.git
```
or download a zip file of the repository [from here](https://github.com/projecthorus/horusbinary/archive/master.zip).


## Building Horus-Demod
If you wish to use the command-line demodulator (Linux/OSX only) instead of FreeDV, follow these instructions. Otherwise, skip to the next section.

### Build Dependencies
We may require a few dependencies to be able to use the new modem. Under Ubuntu/Debian, you can install the required packages using:
```
$ sudo apt-get install subversion cmake build-essential libfftw3-dev libspeexdsp-dev libsamplerate0-dev libusb-1.0-0-dev
```

### Compiling horus_demod
We need to compile the horus_demod binary (taken from the codec2 repository). This can be accomplished by performing (within this directory):
```
$ cd src
$ make
$ cp horus_demod ../
$ cd ../
```

## Configuration File
Copy the example configuration file `user.cfg.example` to `user.cfg`, i.e.:
```
$ cp user.cfg.example user.cfg
```

The file `user.cfg` should then be modified to reflect the callsign you wish to use when uploading data to Habitat.
Simply change the following section as appropriate:
```
[user]
# Your callsign -  used when uploading to the HabHub Tracker.
callsign = YOUR_CALL_HERE

# Your station latitude/longitude, which will show up on tracker.habhub.org.
# These values must be in Decimal Degree format.
# Leave the lat/lon at 0.0 if you do not wish your station plotted on the map,
# or if you are uploading your position via other means (i.e. using chasemapper)
station_lat = 0.0
station_lon = 0.0
# Radio/Antenna descriptions.
# An optional short decription of your radio/antenna setup.
radio_comment = Your Radio Description Here
antenna_comment = Your Antenna Description Here
```


## Receiving Using FreeDV
**NOTE: Horus Binary support is only available in very recent versions of FreeDV.**

Instructions on decoding Horus Binary telemetry using FreeDV are available here: https://github.com/projecthorus/horusbinary/wiki/FreeDV---HorusBinary-Setup-&-Usage-Instructions

## Usage - Horus Demod
The `horus_demod` binary accepts 48khz 16-bit signed-integer samples via stdin, and can decode either RTTY or the MFSK (binary) packets. Successfuly decoded packets are output via stdout, and debug information is provided via stderr.

Suitable audio inputs could be from a sound card input, or from a SDR receiver application such as [GQRX](http://gqrx.dk/).

The `horusbinary.py` python script will accept decoded packets from `horus_demod`, and upload them to the HabHub tracker, for display on a map. Uploading to Habitat can be inhibited using the `--noupload` option. The `--stdin` option tells horusbinary.py to listen for data via stdin, instead of from UDP packets.

We can string these applications together in the command shell using 'pipes', as follows:

### Demodulating from a Sound Card
```
$ sox -d -r 48k -c 1 -t s16 - | ./horus_demod -m binary - - | python horusbinary.py --stdin
```
The above command records from the default sound device.

### Demodulating using rtl_fm
This assumes you want to use an rtl-sdr dongle on a headless Linux machine.
```
rtl_fm -M raw -s 48000 -p 0 -f 434648400 | ./horus_demod -q -m binary - - | python horusbinary.py --stdin
```
Tune 1600 Hz below the expected centre frequency (i.e. 434.650 MHz - 1600 Hz = 434.648400 MHz = 434648400 Hz, as above), and make sure that your dongle has a known ppm adjustment.

### Demodulating using GQRX 
This assumes you have GQRX installed (`sudo apt-get install gqrx` or similar) and working, have set up a USB demodulator over the signal of interest, and have enabled the [UDP output option](http://gqrx.dk/doc/streaming-audio-over-udp) by clicking the UDP button at the bottom-right of the GQRX window.

```
$ nc -l -u localhost 7355 | ./horus_demod -m binary - - | python horusbinary.py --stdin
```
Replace `binary` in the above command with `RTTY` to demodulate RTTY telemetry.

On some platforms nc requires the listen port to be specified with the -p argument. In those cases, use:
```
$ nc -l -u -p 7355 localhost | ./horus_demod -m binary - - | python horusbinary.py --stdin
```

### Headless Demodulation of 4FSK and RTTY Simulataneously
The [start_dual_rtty_mfsk_rx.sh](https://github.com/projecthorus/horusbinary/blob/master/start_dual_rtty_mfsk_rx.sh) script is specifically designed for simultaneous reception of the 4FSK and RTTY payloads that are commonly flown on Project Horus launches. It uses careful selection of FSK demodulator frequency estimator settings to run two demodulators in parallel - one decoding 4FSK, one decoding RTTY. 
This makes the assumption that the RTTY payload is on 434.650 MHz, and the 4FSK payload is on 434.660 MHz. 

Check the various options throughout the script for your use-case. In particular, you may want to adjust the gain settings.
By default this script will output telemetry for both 4FSK and RTTY payloads in horus_udp format on port 55672. This can be received and plotted using chasemapper (when configured correctly).