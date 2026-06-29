Western Digital Marvell is a drive architecture family introduced in 2006 when WD began using controllers manufactured by Marvell for their drives, in contrast to their earlier drives that used in-house controllers (WD70Cxx series). This architecture continues to be used up to the latest drives being produced today.

Early transitional Marvell drives used a firmware architecture similar to the earlier WDC MCU drives, with the same System Area (SA) structure and module format. However by 2007 the new *ROYL* architecture was finalised, a new SA design specific to the Marvell architecture. As such *Marvell* and *ROYL* are often used as synonyms for the same drive architecture, though technically some pre-ROYL drives with Marvell controllers exist. All Marvell architecture drives, regardless of being ROYL or pre-ROYL, use the same Vendor Unique Command (VUC) system with the same functionality.

Standard consumer WD Marvell drives allow unsecured VUC access, up to and including current production models being sold today. However, Self-Encrypting Drive (SED) models such as the *Spyglass* (My Passport) family have security features requiring an unlock handshake before most VUCs can be used.

# Checks

Disksec performs the following checks for WD Marvell drives, listed below:

## Native Information

*Native information* is a VUC operation returning general information about the drive, such as the firmware version and manufacture date. This VUC should always succeed even for SED models with restricted VUC access.

## Read System Area

The WD Marvell architecture System Area (SA) is structured like a file system, with SA modules referred to as files in WD's internal terminology, each identified by an integer ID. This check reads and parses file ID 1, the directory of all files in the SA. If successful, it outputs the total number of files.

## Read Memory

This check attempts to read memory directly from controller RAM. It does this by reading from memory address 0, a fixed address where an ARM exception vector should always be located. It then parses the returned data, validates that it is a valid ARM exception vector, and outputs success if so.

## IRATEMONK

This check scans the drive for Indicators of Compromise (IOCs) of the firmware implant with official cover name *IRATEMONK*. It emulates the logic of the implant's installation and management tool, performing the same checks that tool uses to locate the implant's data-storage location within an infected drive. If successful, it outputs the Cylinder-Head-Sector (CHS) location where the implant's data is stored in the drive's System Area.