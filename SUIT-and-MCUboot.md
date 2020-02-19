At the hackathon, we started work on incorporating Brendan Moran's suitloader example SUIT parser into MCUboot.
Work proceeded in two parts:

1. Some worked on incorporating the suit manifest generator into imgtool, so that `imgtool sign` would accept a `--suit` argument, which will add a SUIT manifest instead of the existing TLV-format manifest.
2. Others worked on including the suitloader suit parser into MCUboot to parse this manifest.