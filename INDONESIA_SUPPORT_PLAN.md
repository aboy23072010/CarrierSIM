# Indonesia support: implementation plan

## Scope

This fork extends the upstream CarrierSIM project with evidence-based diagnostics for Indonesian mobile networks. It does not replace the upstream transfer, backup, journal, recovery, or profile-selection mechanisms.

## Important limitation

CarrierSIM associates a SIM's IMSI with a carrier bundle already present in iOS. It does not create cellular service, issue a carrier entitlement, unlock a SIM/network lock, activate an inactive subscription, or guarantee VoLTE, VoWiFi, 5G, or data service. A bundle change cannot substitute for carrier-side provisioning.

## Planned work

1. Preserve upstream behavior and run the existing offline regression suite before functional changes.
2. Add read-only Indonesian operator identification and diagnostic reporting only where MCC-MNC and operator data can be verified from authoritative sources.
3. Add tests for MCC-MNC parsing, unknown operators, multi-SIM selection, and safe read-only behavior.
4. Do not ship guessed carrier bundle mappings. A mapping is eligible only when the target bundle exists in the device's iOS catalog and its compatibility and intended behavior are documented.
5. Keep profile writes opt-in, backed up, journaled, and recoverable. Never alter activation records, bypass Activation Lock, evade carrier restrictions, or fabricate network credentials.

## Initial operator coverage candidates

The initial audit will investigate Telkomsel, Indosat, XL, Tri, and Smartfren. Their MCC-MNC assignments and current network capabilities must be verified before being added to application data. The list is not a promise that every feature or device is supported.

## Test policy

Report separately:
- upstream offline regression tests;
- new operator-data unit tests;
- static compilation and dependency checks;
- real-device tests, which require an owner-authorized iPhone and SIM and must never be implied by offline tests.
