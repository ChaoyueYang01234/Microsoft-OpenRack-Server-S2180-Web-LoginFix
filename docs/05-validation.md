# 5. Validation and reproducibility

## Web-login validation

Use a private test device and a browser or API client that preserves the BMC session cookie and CSRF token. Validate both the session response and one authenticated dashboard API. Do not publish live credentials, cookies, or session tokens.

Expected success characteristics:

- HTTP 200 from `POST /api/session`;
- `ok: 0` in the response;
- a returned CSRF token and channel field;
- redirect to `#dashboard`;
- HTTP 200 from an authenticated dashboard endpoint.

## KVM validation

KVM validation must be separate from login validation:

1. query `/api/settings/media/adviser`;
2. query `/api/settings/services` and confirm a KVM service entry;
3. query `/api/settings/media/h5viewercfg`;
4. connect to `/kvm` only if a valid token is returned;
5. verify video frames before testing keyboard/mouse input.

The repository's native client probe stopped at step 3 with HTTP 500 on the tested S2180.

## Artifact hashes

The original image hash is recorded in `README_PUBLIC.md`. Hashes for modified images and host-side tools should be recorded in a separate release manifest generated at publication time.
