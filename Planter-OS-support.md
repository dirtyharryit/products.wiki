Dirty Harry Planter is designed to be run on **any recent Debian/Raspbian/Ubuntu version**, or its clones, assuming that **they use systemd** for services management. This includes:

### standard hardware

These Debian/Ubuntu versions are tested in both 32-bit and 64-bit versions on standard computer hardware:

- Dell OptiPlex desktop computers, several models from Core 2 Duo to Core i7-9700
- HP Microservers G8 and G10 (with AMD CPU)
- Acer laptops
- MSI laptops (including Apache model known to have PCIe bus problems on Linux)
- VirtualBox

#### standard Debian and Ubuntu

- Debian Jessie (released 2015-04-25)
- Debian Stretch (released 2017-06-17)
- Debian Buster (released 2019-07-06)
- Ubuntu 16.04 LTS - first version with full support for systemd events
- Ubuntu 16.10
- Ubuntu 18.04 LTS
- Ubuntu 20.04 LTS
- other between-LTS Ubuntu releases should also work, just weren't tested

Also all Debian/Ubuntu clones, eg. Mint, MATE (except for Devuan, see below) should work properly, as long as they don't alter systemd configuration.

#### older Ubuntu versions

Ubuntu 12.04 LTS and 14.04 LTS were tested with older (2017) versions of Planter software and can provide limited functionality by scanning USB devices every minute using crontab, instead of using systemd events. This mode is less effective in the field use, where eg. 30 more seconds can make the difference, but it's mostly enough in laboratory/other static use.

### mobile/embedded hardware

- Raspbian Jessie (Raspberry Pi models 3B and 3B+)
- Raspbian Stretch (Raspberry Pi models 3B and 3B+)
- Raspbian Buster (Raspberry Pi models 3B, 3B+ and 4B)
- TinkerOS (modified Debian Stretch, Asus Tinker Board)
- Ubuntu 16.04 LTS FriendlyELEC (NanoPi NEO-series devices)
- Ubuntu 20.04 LTS (Raspberry Pi model 4B, both 32-bit and 64-bit versions)

### systems NOT supported

#### Devuan

Devuan is a fork of Debian that uses sysvinit or OpenRC instead of systemd, which is the default in newer Debian releases. Dirty Harry Planter relies on systemd events for detecting USB devices, so it won't work properly on Devuan.

#### Red Hat Enterprise Linux, CentOS, Oracle Linux, clones

All these systems should work just fine with Planter - just they have a bit different layout of configuration directories and files, which can require some adjustmets in Planter components. Probably mostly for LED/LCD display drivers.