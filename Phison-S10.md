The Phison S10 or PS3110 is a SATA SSD controller first introduced in 2014, with production ending by approximately 2020. The S10 was largely intended as a successor to the earlier S8 controller, considered high-performance at the time it was generally used in higher-end premium drives.

The S10 controller is believed to have the same security vulnerabilities as the later S11, detailed [here](https://trulycrisp.github.io/drivefirmware/phison_s11).

# Drive Models

The controller used can sometimes vary even between drives with the same model designation, as vendors can change controllers throughout a drive model's production; as such, external branding or model designation alone cannot definitively identify a drive as having a specific controller. Nonetheless, a non-exhaustive list of drive models known to use the Phison S10 is included below.

Vendor | Model
-- | --
Corsair | Force LE
Corsair | Neutron XT
Corsair | Neutron XTi
G.Skill | Phoenix FTL
GoodRAM | Iridium Pro
Integral | UltimaPro X
Kingston | DC400
Kingston | HyperX Savage
Kingston | KC310
Kingston | KC400
Kingston | UV300
Klevv | Urbane U610
Mushkin | Striker
MyDigitalSSD | BP5
MyDigitalSSD | BP5e
OCZ | Trion 100
Patriot | Blast
Patriot | Ignite
PNY | CS1311
PNY | CS2211 XLR8
Seagate | BarraCuda
Seagate | Nytro 141
Silicon Power | Slim S85
Silicon Power | Velox V85
Smartbuy | Firestone
Smartbuy | Ignition 4
Smartbuy | Revival
Sony | SLW-M
Zotac | Premium Edition

# Checks

DiskSec performs the following checks for Phison S10 drives:

## System Info

This check executes the VUC operation *system info*, which returns general information about the drive such as the firmware version and physical flash geometry.

## Read Info Block

This check attempts the VUC operation *read info block*, which reads a set of persistent configuration data from the drive, containing details such as the model name and serial number.

## Read Firmware

This check attempts the VUC operation *verify flash* to read the drive's firmware header, outputting the load address and size of each firmware section.