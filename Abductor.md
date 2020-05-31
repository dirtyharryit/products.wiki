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

3. It can automatically detect and evade detection by several DLP software, eg. Safetica, ObserveIT, or McAfee DLP. Also, it can avoid UAC prompts and password dialogs, so it works fully transparent. In some circumstances, it can automatically elevate its own privileges.

## Additional features

- it can cooperate with Bash Bunny, Rubber Ducky and other similar devices
- it works with any Windows version since XP SP1

## Data writing

- it can compress data on-the-fly using RAR (provided as a part of the solution) to have only 1-2 data write streams to target device, so it can work optimally with small but slow pen drives (eg. SanDisk Ultra Fit 256GB)
- it can copy data using `robocopy` tool, either system version or provided one, to leverage fast SSD portable drives, or Bash Bunny internal drive
- it can detect the best mode automatically, or can be configured to try to use the preferred mode if possible

# Data valuability classifier

The whole Abductor solution is built around the idea, that **some data can be more precious/valuable than others**. Both for attacker, and for the victim.

Classifier uses a set of rules, that implement this idea, to identify the most valuable data on the computer, and copy them to your drive in the best possible order: descending the value. It guarantees, that if you need to break the process after eg. 30 seconds, 4 minutes, 1 hour etc., you will still have the most valuable data, that were possible to copy in that time and conditions.

# Licensing

Abductor is a closed source software, available to buy only for police officers, special agents and corporate red teams. Its usage is always a subject to local legislation, and the user is solely responsible for all potential law infringements and/or misfeasances of duties. Intention of this site and product, is not an incitement for a crime. Rather, Abductor is mainly intended to for use in countries, where using such tools is legal, or at most, can be a subject to possible disciplinary (not legal) action between the end user and his/her employer.

More information is available after signing a Non-Disclosure Agreement.

# Pricing

Abductor pricing starts with as low as $20.000 (excluding taxes), and always includes preparing a custom version for each client.
