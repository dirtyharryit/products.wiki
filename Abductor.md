# Overview

Abductor is a Windows-based software for very quick computer data interception to USB drive. It can enumerate:

- local drives (including encrypted but mounted or mountable without password dialog, eg. Bitlocker)
- other local devices (eg. CD/DVD)
- network shares: mounted as drives, or even not mounted, but not requiring password (yet)
- databases on local MSSQL instances that don't require password
- various computer/network settings

## Why Abductor? There were several similar tools previously...

The power of Abductor comes from the combination of 3 aspects:

1. It can run:

- in stealth mode - hidden as 1 of 10 anti-virus products, that is automatically detected on the computer (eg. AVG, ESET, BitDefender, Kaspersky, McAfee and others)
- in disguised mode - disguised as eg. music player, Excel spreadsheet (that automatically uses either Excel of LibreOffice, and IS a fully-working spreadsheet) or other program (there are over 60 prepared ready-to-use disguises, all of which resembles some real functionality, including highly specialized software for many brands)

2. It doesn't just copy everything - the heart of Abductor is **data valuability classifier**, that copies data in proper order, so if the operation will be aborted after eg. 30 seconds, you already have the most valuable data that was possible to copy during such time

3. It can automatically detect and evade detection by several DLP software, eg. Safetica, ObserveIT, or McAfee DLP. Also, it can avoid UAC prompts and password dialogs, so it works fully transparent.

## Additional features

- it can cooperate with Bash Bunny, Rubber Ducky and other similar devices
