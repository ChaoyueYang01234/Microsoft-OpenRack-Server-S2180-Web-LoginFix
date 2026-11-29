# Public export manifest

This directory is the reviewable public tree for the S2180 AMI research project.

It intentionally contains documentation and artifact hashes only. Raw firmware, extracted vendor filesystems, Redis/JFFS2 databases, serial captures, browser sessions, and device-specific credentials remain outside this tree.

The documented factory account `admin` / `admin` is approved solely as a reproducibility note; use it only on an isolated lab network and change it immediately.

## Authorized firmware artifact

S2180BMC.bin is included under the project maintainer's explicit authorization. It is the original 32 MiB AMI image documented in the research notes. Users must verify its SHA-256 before programming and confirm their legal right to redistribute vendor firmware in their jurisdiction.
