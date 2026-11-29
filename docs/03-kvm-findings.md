# 3. KVM and AMI feature findings

## Confirmed software capability

The AMI web frontend includes a Remote Session/KVM page, KVM launch routes, Adviser configuration calls, virtual-media entries, and the AMI KVM WebSocket path. The authenticated test account returned `extendedpriv=259` (`0x103`), which includes the frontend KVM permission bit.

## Live failure

The tested S2180 runtime produced:

```text
GET /api/settings/media/adviser
500 Error getting the licenses (code 1047)

GET /api/remote_control/get/kvm/launch
500 Error in downloading Java sol file (code 11271)
```

The service list did not include a registered `kvm` service. From the restricted serial shell, no `adviserd`/KVM process and no `/dev/video*`, `/dev/fb*`, or `/dev/hid*` nodes were observed. Ports 7578 and 7582 were not reachable from the management workstation.

## Interpretation

These results prove that the web UI and permission path exist. They do not prove that this particular S2180 SKU has an active AMI KVM entitlement or that the board routes host VGA to AST2500.

The current evidence is consistent with one or more of:

- missing or invalid OEM KVM/Adviser entitlement;
- failed license/status service;
- disabled or absent Adviser runtime;
- board-specific VGA routing/configuration differences;
- missing video/HID driver initialization;
- firmware and board configuration mismatch.

Do not describe KVM as working in the release. It remains unresolved.

## Independent client experiment

`stevenjoezhang/megarac-kvm-rs` was built and tested as a host-side native Rust client. It independently reproduced the failure at `/api/settings/media/h5viewercfg` with HTTP 500, before WebSocket negotiation. This confirms that a different client cannot bypass the missing BMC-side KVM backend.
