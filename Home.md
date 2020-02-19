Welcome to the siot-hackathon.github.io wiki!

* [[Topic assignments]]
* [[SUIT and MCUboot]]
* [[SUIT - Integrate t_cose to RIOT-OS]]
* [[SUIT parser running on OP‐TEE]]
* [[Update SUIT implementation in RIOT]]

## TEEP

### Specification Questions 

* How is requested ta list encoded
* How is REQUEST data_items to be handled?  Mandatory or hint?  Which one controls requested ta list?
* Is the NONCE conditionally mandatory when attestation(1) is present?
* Which alg should TAM use if it has multiple?  How know if client supports alg?
* ERR_CODE values not defined
* What media type (Content-Type and Accept): 
  * application/cose (jose)
  * application/teep+cose (jose)
  * application/teep+cbor (json)
* JSON format TEEP protocol field names (in github issue)
* Syntax and semantics of TA ID changed to string
* Clarifications regarding signing and encryption in the TEEP spec needed. 

### Coding

* TAM implementation in JSON/JOSE in Java using Nimbus (JOSE) library running on Tomcat server [ECC and RSA]
* TAM implementation in JavaScript using JWS (NodeJS) [RSA only]
* JOSE with TEEP capability to device side (C implementation - closed source) [RSA only]
* TAM & Device-side C-based implementation of TEEP protocol using the Open Enclave SDK (JSON only)
* Documentation 
* Got OpenEnclave SDK working. 

Code will be uploaded to Github repos. (Links to be added)

