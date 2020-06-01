# Overview 

Kali is a Linux-based solution for computer data interception to USB drive. It can enumerate all block devices connected to the computer, recognize filesystems and copy data to connected USB device.

It works as separate operating systems, booted from USB drive, so:
- it automatically evades all anti-virus, DLP, SIEM and other security software
- it works without knowing any Windows-level passwords
- however it can access only local resources (and FTP, see below), but it can't copy data from network shares

# When [Abductor](Abductor)?

- you are extremely short on time
- Windows is booted
- screen is not locked
- possibly you can even trick user to connect the device and run the solution (eg. to play mp3 music)
- you want access also to network shares

# When Kali?

- you have more time (but still not enough to do everything yourself), or you are an agent, not IT guy
- computer/Windows is off...
- or the screen is locked...
- or the computer is very tightly protected and you don't want to risk detection

# Additional features in commercial versions

### exclusions

### FTP access

Kali can look for Total Commander's `wcx_ftp.ini` files with encrypted passwords to FTP servers, automatically decode these passwords, connect to these FTP servers, and copy data from them to USB drive.

The advantage of this technique is clear: FTP servers sees (and logs) the copied files from the victim computer, not from your private computer.

### face detection and recognition

Kali can leverage OpenCV library to detect and recognize faces on copied photos.

# Licensing

Kali comes in two different versions:
- commercial, available to buy only for police officers, special agents and similar authorized people
- open source, available for corporate red teams and IT security researchers

Usage of any of these versions is always a subject to local legislation, and the user is solely responsible for all potential law infringements and/or misfeasances of duties.

Intention of this product, is not an incitement for a crime. Rather, Kali is mainly intended to for use in countries (eg. China, Brazil etc.), where using such tools is legal, or at most, can be a subject to possible disciplinary (not legal) action between the end user and his/her employer.

## open source components

- Kali Linux
- OpenCV
- algorithm copied from https://github.com/theevilbit/tcpwrecovery
- open source parts published here: https://github.com/pisecurity
