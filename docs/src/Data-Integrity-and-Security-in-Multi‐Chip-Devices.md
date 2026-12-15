## Overview

Combining multiple chiplets into a single system poses more difficulties in ensuring the entire package is secure - a single vulnerable chip or communications bus renders the entire system vulnerable.

## Primary Attack Vectors

Security can be breached in a variety of ways, which we refer to here as an "attack vector".
The most likely attack vectors are listed below, but this is by no means an exhaustive list.

- **Supply chain vulnerabilities**
  - Counterfeit chips
  - Malicious IP / hardware trojans
- **Man-in-the-middle attacks**
- **Physical vulnerabilities**
  - Side-channel attacks e.g. thermal and power monitoring
  - Backdoor access through test interfaces

## Chip Design Security Standards

At the time of writing, there is a lack of defined security procedures and standards for developing these chiplets, making coordination between different manufacturers more difficult.

## Zero Trust Architectures

The safest approach when integrating multiple chiplets is to assume a "zero trust architecture", where the designer assumes that any of the chips could be compromised rather than just the user-facing ones.

Current suggestions to resolve this problem are:
- **Hardware root-of-trust**
  - Incorporate a trustworthy "controller" chip, which handles the initial startup and verification procedures for every chip in the package on boot.
  - This requires each peripheral chip to include an "unclonable" key in ROM which is read by the controller chip. The peripheral isn't brought online unless this key is verified.
- **Inter-chip encryption**
  - For example incorporating hardware AES encryption into the UCIe interconnect.
- **Network isolation**
  - Only provide peripherals with limited access to specific data buses and memory locations.
  - Internal firewalls which trigger an exception if a peripheral chip attempts to access memory allocated to a different device.
- **Secure test interfaces**
  - Require anyone attempting to access the physical test interface pins to first provide a cryptographic key before use. The test interface remains hardware-disabled until unlocked.
  - Use a "lifecycle" register to inform the chip of its current status. For example, if the register is set to "testing", the interface is enabled. When being shipped, the finalised firmware is uploaded which changes the register to "shipped" and disables the interface permanently.