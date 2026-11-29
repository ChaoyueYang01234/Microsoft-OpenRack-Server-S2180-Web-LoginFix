# 7. Repository file map

## Core public documentation

- `README_PUBLIC.md` — public project entry point
- `docs/01-project-overview.md` — scope and workstreams
- `docs/02-web-login-fix.md` — root cause, repair, and physical validation
- `docs/03-kvm-findings.md` — KVM capability and unresolved backend issue
- `docs/04-firmware-layout.md` — image structure and static analysis
- `docs/05-validation.md` — repeatable validation method
- `docs/06-security-and-redaction.md` — release safety policy
- `docs/08-release-checklist.md` — publication checklist

## Evidence and research

- `S2180_preliminary_report.md`
- `S2180_AMI_login_diagnostic_20261101.md`
- `S2180_AMI_login_diagnostic_20261101_addendum.md`
- `S2180_KVM_diagnostic_20261101.md`
- `S2180_megarac_kvm_rs_20261101.md`
- `S2180_browser_diagnostic_20261031.md`
- `openbmc-s2180/` — separate paused OpenBMC research workstream

## Private or restricted material

- `Backup/`, non-authorized raw images, `.jffs2`, `.rdb`, `.gz`, extracted proprietary root files, browser/session artifacts, serial logs, and live diagnostic captures.
- These should remain outside a public Git repository or be replaced with sanitized excerpts.
