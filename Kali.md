# Overview 

Kali is a Linux-based solution for computer data interception to USB drive. It can enumerate all block devices connected to the computer, recognize filesystems and copy data to connected USB device.

It works as separate operating systems, booted from USB drive, so:
- it automatically evades all anti-virus, DLP, SIEM and other security software
- it works without knowing any Windows-level passwords
- however it can access only local resources (and FTP, see below), but it can't copy data from network shares

# When [Abductor](Abductor)?

1. Windows is running,
2. screen is not locked,
3. you have physical access to keyboard and USB port.

- you are extremely short on time
- possibly you can even trick user to connect the device and run the solution (eg. to play mp3 music)
- or you work on a someone's computer (eg. on workshop), but can't connect/run anything suspicious
- you want access also to network shares

# When Kali?

- you have more time (eg. 10-30 minutes total)
- computer/Windows is off, or the screen is locked, or you don't have USB access
- the computer is very tightly protected and you don't want to risk detection

# Licensing

Kali comes in two different versions:
- commercial, available to buy only for police officers, special agents and similar authorized people
- open source, available for corporate red teams and IT security researchers

Usage of any of these versions is always a subject to local legislation, and the user is solely responsible for all potential law infringements and/or misfeasances of duties.

Intention of this product, is not an incitement for a crime. Rather, Kali is mainly intended to for use in countries (eg. China, Brazil etc.), where using such tools is legal, or at most, can be a subject to possible disciplinary (not legal) action between the end user and his/her employer.

## is it safe to make the open source version available for anyone?

We believe that yes. The difference between IT security researchers', or corporate red teams' work, and police/detective/agent's work, is that the first ones work in a controlled environment, where penetration tests can be prepared in cooperation with business teams, physical security and other engaged people in a way, that will give enough time to use Kali in the open source version. And in fact, there are more powerful tools already available. So, releasing free version of Kali as open source and making it available to anyone, doesn't create any threat.

On the other hand, commercial version of Kali is meant for police officers, detectives, special agents etc., who work against **real suspects** in real situations, when asking for more time is impossible.

## open source components

- Kali Linux (https://cdimage.kali.org/kali-2020.1b/kali-linux-2020.1b-live-i386.iso)
- OpenCV (https://opencv.org/)
- algorithm copied from https://github.com/theevilbit/tcpwrecovery
- open source parts published here: https://github.com/pisecurity

# The power of commercial version

### support for file/directory exclusions

The main difference between open source and commercial versions of Kali is that open source version copies all contents of enumerated filesystems to your USB drive. Depending on the amount of data, and write speed of your chosen USB drive (especially if that's a pen drive instead of full SSD external drive), this can tak even multiple hours.

The commercial version is equipped with a list of file/directory exclusions (including wildcards and multi-depth exclusions), which avoids wasting time on copying useless data, and speeds up the whole operation. At the time of writing these words, the exclusions list contains about 250 exclusions. And it allows **intercepting average computer with big amount on user-generated data in 6 to 20 minutes instead of multiple hours** (assuming fast CPU and Samsung SSD T5 as target drive).

### FTP access

Kali can look for Total Commander's `wcx_ftp.ini` files with encrypted passwords to FTP servers, automatically decode these passwords, connect to these FTP servers, and copy data from them to USB drive.

The advantage of this technique is clear: FTP servers sees (and logs) the copied files from the victim computer, not from your private computer.

### face detection and recognition

Kali can leverage OpenCV library to detect and recognize faces on copied photos, and can be integrated with our [Face](Face) solution.

### integration with Jericho engine

Kali can use [Jericho](Jericho) engine to prepare photos and write them directly to the intercepted computer - assuming that the computer runs Linux with `ext3` or `ext4` filesystem, without any encryption. If you're interested specifically in Jericho, take a look at [Planter](Planter) device.
