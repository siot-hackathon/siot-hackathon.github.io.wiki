## Starting point before hackathon

Implementation available in RIOT's [Master branch](github.com/RIOT-OS/RIOT/tree/master/examples/suit_update)
 - compliant with draft-ietf-suit-manifest-00
 - full workflow : 
 new image/manifest generation + upload to repo
 transfer over CoAP, 
 verification on IoT device running RIOT, 
 install & boot update

- Useful : a VM for newbies see [here](github.com/future-proof-iot/RIOT/wiki/SUIT-Tutorial-and-Hackathon-Berlin-2020) 

## Work done at the Hackathon

Hands-on with latest draft (draft-ietf-suit-manifest-03)

- Done : manifest-03 generator integrated in RIOT build system
- Refactored code + added unittests (=> improved maintainability) 
- On-going : updating manifest parser to support manifest-03

## What did we learn?

- Detected some glitches in the manifest generator (Brendan was informed and fixed them ;)  

- Structure of the manifest is hard to grasp ( => add some graphical representation?)
