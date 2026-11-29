# S2180 AMI / MegaRAC Research

This repository documents the investigation and repair of a ZT Systems / Microsoft S2180 BMC based on the AMI MegaRAC SP-X firmware stack and an ASPEED AST2500.

The primary purpose of this project is to diagnose and repair the original S2180 AMI web interface login failure. KVM analysis and the abandoned OpenBMC port are supporting workstreams, not the project's main deliverable.

## Main result

The major confirmed breakthrough is a repair for the original AMI firmware's web-login failure. The login path failed after PAM authentication because the REST service could not obtain channel information and returned error `17002`. A narrowly scoped firmware repair restored the web session path. The repair was validated on the physical BMC: the login API returned HTTP 200, the browser redirected to `/#dashboard`, and an authenticated dashboard API returned HTTP 200.

The project also established that the original firmware contains AMI KVM/Adviser UI and protocol paths, but the tested S2180 runtime does not currently expose a working KVM backend. The KVM permission bit is present, while the Adviser license/status endpoint fails with code `1047`, the launch endpoint fails with code `11271`, no KVM service is registered, and no video/framebuffer/HID nodes were observed in the restricted shell.

## Scope

- Original AMI firmware analysis and repair
- S2180 / AST2500 flash layout, device tree, and runtime diagnostics
- Web authentication and channel-privilege failure analysis
- AMI Remote Session / KVM capability investigation
- Archived OpenBMC porting experiments, clearly separated from the AMI work

## Important boundary

The OpenBMC port is an exploratory, paused workstream. It is not the source of the web-login fix and must not be used as the runtime baseline for the AMI conclusions.

## Public reading order

1. [Project overview](docs/01-project-overview.md)
2. [Web-login failure and repair](docs/02-web-login-fix.md)
3. [KVM and AMI feature findings](docs/03-kvm-findings.md)
4. [Firmware layout and static analysis](docs/04-firmware-layout.md)
5. [Validation and reproducibility](docs/05-validation.md)
6. [Security, redaction, and release policy](docs/06-security-and-redaction.md)
7. [Repository file map](docs/07-file-map.md)
8. [Open-source release checklist](docs/08-release-checklist.md)

## Original firmware baseline

- File: `S2180BMC.bin`
- Size: 32 MiB (`33,554,432` bytes)
- Firmware family: AMI MegaRAC SP-X / WolfPass K5
- Reported firmware version: `3.03.00`
- SoC: ASPEED AST2500
- Original SHA-256: `E0195880467871C5D1D332DA1AABF2134F47EB56D0F11D7D8175FC4BA19BE52F`

## Factory web-login account used for reproduction

The original test image accepted the factory/default web account `admin` / `admin`. This is intentionally documented because it is part of the reproducibility record and is not treated as a secret. Use it only on an isolated lab network, and change it immediately after first login.

## Reproducibility

The public documentation records methods, evidence, and hashes. Proprietary or device-specific inputs are intentionally excluded from a public release by default. See the release checklist before publishing any binary, configuration dump, Redis database, browser session, serial log, or credential-bearing artifact.

## Credits and references

- AMI MegaRAC SP-X public product materials
- ASPEED AST2500 public product materials
- `stevenjoezhang/megarac-kvm-rs` for the independent native KVM client experiment
- AMI OSSW and Intel/WolfPass reference material used for static comparison only

## Licensing

Original code and analysis utilities use Apache-2.0. Original documentation uses CC BY 4.0. The included firmware image is governed by LICENSES/FIRMWARE-NOTICE.md and is not relicensed by Apache-2.0 or CC BY 4.0.

## Final repaired firmware

The final physically validated web-login repair is S2180-web-channel-fallback-v2-20261101.bin. Its SHA-256 is 25F921A4F29E46D20AF3661DBA515027F58DC7F4374E39319CD744ABDA92FCD1. Verify the hash before programming. This image changes the original AMI REST channel/privilege fallback path and should be used only on authorized, isolated test hardware.
