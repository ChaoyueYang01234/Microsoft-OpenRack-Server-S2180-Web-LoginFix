# 6. Security, redaction, and release policy

This project contains material that must not be published unchanged.

## Keep private

- raw BMC images and programmer dumps unless redistribution rights are confirmed;
- Redis RDB files, JFFS2 configuration dumps, account databases, cookies, session files, API responses containing tokens, and browser traces;
- serial logs containing usernames, passwords, MAC addresses, IP addresses, or host identifiers;
- SSH host keys and private keys;
- files containing real management addresses or non-public credentials;
- proprietary AMI binaries, libraries, and extracted root filesystems unless the license permits redistribution.

## Safe to publish after review

- sanitized diagnostic reports;
- source-analysis notes and file-layout diagrams;
- hashes and metadata for privately held images;
- generic scripts with credentials removed and destructive operations disabled;
- links to upstream AMI, ASPEED, OpenBMC, and megarac-kvm-rs resources;
- the high-level description of the web-login failure and validation method.
- the original `S2180BMC.bin` image when the project maintainer has explicitly authorized its redistribution.

## Required redaction pass

Before pushing to a public forge, search for:

```text
192.168.114.
password
Password
secret
CSRF
QSESSION
redis-dump
BEGIN OPENSSH PRIVATE KEY
root@
<non-public credentials>
<known usernames>
<known passwords>
```

Replace live values with placeholders such as `<BMC_IP>`, `<USERNAME>`, and `<PASSWORD>`. Review binary files separately; text search is not sufficient for embedded credentials or proprietary content.

### Approved reproducibility credential

The factory/default web account `admin` / `admin` is explicitly approved for documentation in this repository because it is part of the reproducibility record. It must be labeled as a public lab credential, used only on an isolated network, and changed immediately after first login. No other account password, token, cookie, or password hash is approved for publication.

## License decision

Choose a repository license only for original documentation, scripts, and patches. Do not imply that AMI firmware, AMI binaries, vendor SDKs, or third-party codec binaries are relicensed by this project.

For this export, the project maintainer has explicitly authorized publication of the original `S2180BMC.bin` image. Keep its provenance and SHA-256 in the manifest, and do not infer that authorization for other vendor images or extracted components.

