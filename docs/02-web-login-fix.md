# 2. Web-login failure and repair

## Original failure

The original AMI web page loaded, but valid management users received an HTTP 401 response. The decisive backend response was:

```json
{"error":"Error In Getting the Channel Info","code":17002}
```

This was not the same as a bad password. The web service authenticated through PAM, then failed while resolving the user's channel/privilege information.

## Root cause

Static analysis and runtime evidence isolated the failure to the AMI REST authentication path:

1. PAM authentication could succeed.
2. The REST service called the AMI channel-information path.
3. Channel information failed on the affected image/configuration.
4. The REST service converted that failure into error `17002` and stopped the login flow.

Changing the password, adding an IPMI user, or editing the Redis account database did not address this failure because the blocking operation occurred after authentication.

## Repair approach

The final repair was intentionally narrow and kept the original AMI image structure. It modified the REST service and privilege fallback behavior so that a successful PAM login could complete when the channel lookup failed in this platform-specific path.

The exact patch offsets and binary instructions are recorded in the local diagnostic reports and build artifacts. They should be reviewed carefully before publication because the fallback changes privilege handling and must only be used on an isolated, authorized test system.

## Physical validation

After the working repair was flashed and the active file hashes were confirmed:

- `POST /api/session` returned HTTP 200.
- The response contained `privilege: 4`, `user_id`, `channel`, and a CSRF token.
- The browser redirected to `https://<BMC>/#dashboard`.
- An authenticated dashboard API returned HTTP 200.
- The dashboard rendered firmware information and administrator controls.

## Security note

The fallback behavior is not a general-purpose security improvement. If channel lookup fails, a PAM-authenticated account may receive administrator treatment. Public releases should document this explicitly and should not include real credentials or live device addresses.
