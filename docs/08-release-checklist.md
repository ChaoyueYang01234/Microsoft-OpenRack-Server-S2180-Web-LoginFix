# 8. Open-source release checklist

- [ ] Create a fresh public repository or a clean export branch.
- [ ] Keep all non-authorized raw images and proprietary AMI files outside the public tree; the explicitly authorized `S2180BMC.bin` is the sole exception.
- [ ] Remove non-public credentials, cookies, CSRF tokens, session IDs, private keys, IP addresses, MAC addresses, and hostnames.
- [ ] Remove browser CDP traces that contain live session state.
- [ ] Review Redis/JFFS2/config dumps for account records and device identity.
- [ ] Confirm redistribution rights for AMI, ASPEED, Intel, and third-party binaries.
- [ ] Publish only original documentation, sanitized scripts, hashes, and patch descriptions unless redistribution is authorized.
- [ ] Explain that the web-login fix was physically validated.
- [ ] Explain that KVM remains unresolved and is not claimed as working.
- [ ] Record the exact commit or release tag for `megarac-kvm-rs` used in the client experiment.
- [ ] Add a `SECURITY.md` contact and a clear warning against exposing a BMC to the public Internet.
- [ ] Tag the first release with a date and a manifest of public files.
- [ ] If documenting `admin` / `admin`, label it as the factory/default lab credential and retain the isolation warning.
