# 4. Firmware layout and static analysis

## Image observations

The original 32 MiB image contains AMI FMH/U-Boot metadata, a main XZ-compressed SquashFS, a small secondary SquashFS, kernel/device-tree payloads, and firmware metadata identifying WolfPass K5 / S2180.

The extracted AMI root contains:

- `spx_restservice` and AMI privilege libraries;
- AMI web assets and API routes;
- `ncml.conf` with web, KVM, CD-media, HD-media, SSH, telnet, and SOL service definitions;
- Adviser configuration libraries;
- license scripts and status files;
- board-specific IPMI, sensor, fan, and power-control components.

## Version caveat

The public AMI OSSW source snapshot used for comparison is v12-update-3.00-K5, while the physical image reports v3.03.00. Source correlation is useful for understanding layout and feature names but is not proof of binary or board-level equivalence.

## OpenBMC separation

The OpenBMC DTS, images, and build notes are retained under the OpenBMC workstream. They must not be used as evidence that the AMI image has the same device tree, sensor topology, KVM stack, or power GPIO mapping.
