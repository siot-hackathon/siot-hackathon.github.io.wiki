At the hackathon, we started work on incorporating Brendan Moran's suitloader example SUIT parser into MCUboot.
Work proceeded in two parts:

1. Some worked on incorporating the suit manifest generator into imgtool, so that `imgtool sign` would accept a `--suit` argument, which will add a SUIT manifest instead of the existing TLV-format manifest.
2. Others worked on including the suitloader suit parser into MCUboot to parse this manifest.

## Status and end of Hackathon

1. imgtool has been enhanced to accept a `--suit` argument. This uses Brendan's manifest generation code (also in Python) to add a SUIT manifest. The manifest generated is just an example, and is not based on the payload. However, it is properly signed with the ecdsa root key used by MCUboot. This SUIT manifest is placed immediately following the image with the same manifest header used by the TLV manifest, but with a different magic number.
2. `boot_go` has been replaced with a `suit_go` which looks for this header, copies out the manifest, and passes it to the suit validation code. At this time, it extracts the sequence number from the suit manifest. This code would be used to determine the appropriate image to use.