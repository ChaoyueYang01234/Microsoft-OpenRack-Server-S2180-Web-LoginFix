# 1. Project overview

## Hardware and firmware

The target is a Microsoft / ZT Systems S2180 server BMC using an ASPEED AST2500. The original image is a 32 MiB AMI MegaRAC SP-X / WolfPass K5 image with reported firmware version 3.03.00 and a Linux 5.4.41 AMI kernel.

The investigation used physical BMC access through the management network, a restricted serial shell, a serial-to-TCP bridge, browser CDP, static extraction of SquashFS/JFFS2 content, and a separate Linux build host.

## Workstreams

The web-login repair is the project's main deliverable. KVM analysis and OpenBMC porting are secondary workstreams.

### A. AMI original firmware — completed breakthrough

This is the primary workstream. It diagnosed and repaired the web-login path while preserving the original AMI software stack.

### B. KVM investigation — unresolved

The firmware contains KVM UI/protocol components, but the live system does not expose a functioning Adviser/KVM backend. This is documented separately and should not be presented as a solved feature.

### C. OpenBMC port — paused experiment

An OpenBMC image was built and boot-tested during the investigation. It is retained as research material only. Its hardware support was incomplete and it is not the basis for the web-login repair.

## Evidence standard

Each conclusion is labeled as confirmed, strongly supported, inferred, or unresolved. A firmware string or UI element is not treated as proof that the corresponding hardware feature works.
