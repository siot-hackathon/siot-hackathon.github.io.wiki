I worked on the `t_cose` integration into the RIOT-OS to be used in its SUIT module. After having discussed with Kaspar and Koen, we concluded that it would be nice to have `t_cose` library in RIOT-OS. For this purpose, I created `QCBOR` and `t_cose` packages in `RIOT/pkg`. They are compiled and linked correctly. I will create a pull request as soon as possible.

I planned to replace `libcose` functions by `t_cose` ones but I didn't have enough time. It would have allowed us to compare the memory footprint and the performance of these two libraries.

I enjoyed having worked on CBOR and COSE in this hackathon. I expect to be more competent on them and eventually to integrate SUIT in the project I am currently working on.

Thanks a lot!

Aydogan Ersoz
Acklio