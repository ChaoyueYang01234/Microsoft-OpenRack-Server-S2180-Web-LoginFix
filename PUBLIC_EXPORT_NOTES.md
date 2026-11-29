# Public export notes

This file is a staging marker. The working directory contains private device evidence and proprietary firmware. Do not publish the whole working directory as-is.

Prepare a clean export containing only:

- `README_PUBLIC.md`
- `docs/`
- sanitized original scripts and source-analysis notes
- hashes/metadata for privately held firmware
- licenses for original and third-party material

Keep `Backup/`, raw images, extracted AMI files, account databases, session artifacts, and live logs outside the public repository.

The factory/default account `admin` / `admin` is an explicitly approved documentation item for this project. Include it only in the reproducibility documentation, with the isolation and immediate-password-change warning. Do not include any other live or generated credentials.
