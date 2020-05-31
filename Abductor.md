# Overview

Abductor is a Windows-based software for very quick computer data interception to USB drive. It can enumerate and copy:

- local drives (including encrypted but mounted or mountable without password dialog, eg. Bitlocker)
- connected USB/other external drives (including encrypted but mounted or mountable without password dialog, eg. Bitlocker)
- other local devices (eg. CD/DVD)
- network shares: mounted as drives, or even not mounted, but known and not requiring password (yet)
- databases on local MSSQL instances that don't require password
- various computer/network settings

## Why Abductor? There were several similar tools previously...

The power of Abductor comes from the combination of 3 aspects:

1. It can run:

- in stealth mode - hidden as 1 of 10 anti-virus products, that is automatically detected on the computer (eg. AVG, ESET, BitDefender, Kaspersky, McAfee and others)
- in disguised mode - disguised as eg. music player, Excel spreadsheet (that automatically uses either Excel of LibreOffice, and IS a fully-working spreadsheet) or other program (there are over 60 prepared ready-to-use disguises, all of which resembles some real functionality, including highly specialized software for many brands)

2. It doesn't just copy everything - the heart of Abductor is [**data valuability classifier**](Data-valuability-classifier), that copies data in proper order, so if the operation will be aborted after eg. 30 seconds, you already have the most valuable data that was possible to copy during such time.

3. It can automatically detect and evade detection by several DLP software, eg. Safetica, ObserveIT, or McAfee DLP. Also, it can avoid UAC prompts and password dialogs, so it works fully transparent. In some circumstances, it can automatically elevate its own privileges. And, if possible, it uses a system version of `robocopy` tool to avoid restrictions imposed by SRP, AppLocker or other tools.

## Additional features

- it can cooperate with Bash Bunny, Rubber Ducky and other similar devices
- it works with any Windows version since XP SP1

## Data writing

- it can compress data on-the-fly using RAR (provided as a part of the solution) to have only 1-2 data write streams to target device, so it can work optimally with small but slow pen drives (eg. SanDisk Ultra Fit 256GB)
- it can copy data using `robocopy` tool, either system version or provided one, to leverage fast SSD portable drives, or Bash Bunny internal drive
- it can detect the best mode automatically, or can be configured to try to use the preferred mode if possible

# What kinds of data are recognized?

Our standard version is tuned to recognize polish data and applications:
- various documents, photos and other unstructured user-generated data (as described above)
- legal - eg. notary/attorney data and access to central registries (by penetrating installed software, mainly Wolters Kluwer products)
- medical (by penetrating installed software, eg. Kamsoft, DrEryk, Comarch)
- from ERP systems of various size (from small "Symfonia" systems up to Oracle deployments)
- source code (separating the actual code from artifacts and other unneeded stuff, eg. Android user projects from Android AVD images)

We can prepare rules specific for any other country. However, in some cases we may need customer's assistance in getting access to some specialized/restricted software.

# Licensing and legal info

Abductor is a closed source software, available to buy only for police officers, special agents and corporate red teams. Its usage is always a subject to local legislation, and the user is solely responsible for all potential law infringements and/or misfeasances of duties.

Intention of this product, is not an incitement for a crime. Rather, Abductor is mainly intended to for use in countries (eg. China, Brazil etc.), where using such tools is legal, or at most, can be a subject to possible disciplinary (not legal) action between the end user and his/her employer.

More information is available after signing a Non-Disclosure Agreement.

# Pricing

Abductor pricing starts with as low as $20.000 (excluding taxes), and always includes preparing a custom version for each client.
