https://github.com/mcr undertook to enable a Scalys Grapeboard with a physical TPM, and also an RPI4 with a physical TPM.  In the end, both boards used the pi3g from https://letstrust.de/.
There was some belief at the beginning of the event that the Scalys Grapeboard had a physical TPM hidden on it somewhere, although the specs did not show such a thing.  The belief stemmed because the web site promises that the TrustedRouter uses secureboot. 
We believe that a fTPM could be deployed in the ARM TrustZone, but we did not have such a thing.
We initiated investigation about obtaining such a thing.
And we found such a thing here: https://github.com/microsoft/ms-tpm-20-ref/tree/master/Samples/ARM32-FirmwareTPM

The Scalys Grapeboard was booted with the pi3g attached, and no blue smoke came out.  Getting beyond that requires edits to the Device Tree  (dtb) to enable the appropriate pins as SPI interfaces, and declare that there is a pi3g.  This is relatively easy to do on the RPI4, as the boot process includes a config.txt.  This was not done as there was not people/time.

With the RPI4, the tpm2-tss software from github was compiled and installed, and then the SIT-Fraunhoffer Charra software applied on top of it.   There are issues with which part of the repo to use, and some parts of the TPM2 software is just unnecessary and causes confusion (i.e. the tpm2-tools).

Things appear to go okay, and then there is an error that we determined must have been returned by the TPM itself.  It is logged beginning with: ERROR:esys:src/tss2-esys/api/Esy... with 3d5 as the error code.
(Not correctly captured in notes)

This was seen from the incomplete strace output:

    send(10, "\200\2\0\0\0I\0\0\1X\200\0\0\377\0\0\0\t@\0\0\t\0\0\0\0\0\0\24I\257\372"..., 73, MSG_NOSIGNAL) = 73
    poll([{fd=10, events=POLLIN|POLLPRI|POLLRDHUP}], 1, -1) = 1 ([{fd=10, revents=POLLIN}])
    clock_gettime(CLOCK_MONOTONIC, {tv_sec=20842, tv_nsec=447331076}) = 0
    recv(10, "\200\1\0\0\0\n\0\0\3\325", 10, 0) = 10


It will be necessary to examine the encoding in the software and what the TPM2 specification expects.
Not all 73 bytes are logged above, but the experiment can be repeated easily if we need more information.
