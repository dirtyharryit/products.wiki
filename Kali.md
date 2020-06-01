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

- you have more time (but still not enough to do everything yourself, or you are an agent, not IT guy)
- computer/Windows is off...
- or screen is locked...
- or the computer is very tightly protected and you don't want to risk detection
