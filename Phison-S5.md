The Phison S5 or PS3105 is a SATA SSD controller first introduced in 2011, with production ending by approximately 2014. The S5 was unpopular with a poor reputation due to low performance relative to other controllers of the era.

The S5 controller is believed to have the same security vulnerabilities as the later S11, detailed [here](https://trulycrisp.github.io/drivefirmware/phison_s11).

# Drive Models

The controller used can sometimes vary even between drives with the same model designation, as vendors can change controllers throughout a drive model's production; as such, external branding or model designation alone cannot definitively identify a drive as having a specific controller. Nonetheless, a non-exhaustive list of drive models known to use the Phison S5 is included below.

Vendor | Model
-- | --
Patriot | Torqx 2
Crucial | V4
Corsair | Nova
Corsair | Nova 2
MyDigitalSSD | Bullet Proof
Silicon Power | Extreme E25

# Checks

DiskSec performs the following checks for Phison S5 drives:

## System Info

This check executes the VUC operation *system info*, which returns general information about the drive such as the firmware version and physical flash geometry.

## Read Info Block

This check attempts the VUC operation *read info block*, which reads a set of persistent configuration data from the drive, containing details such as the model name and serial number.

## Read Memory

This check attempts the VUC operation *read register* to read directly from controller memory. It does this by reading from memory address 0, a fixed address where an ARCompact vector table should always be located. It then parses the returned data, confirms it is a valid ARCompact vector table, and outputs success if so.
