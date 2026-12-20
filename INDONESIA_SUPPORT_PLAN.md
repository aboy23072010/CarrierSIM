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

## Verified Indonesian PLMN labels added

The first read-only identification update adds these MCC-MNC labels from the ITU E.212 assignment table (Operational Bulletin 1353, 1 December 2026): 510-00 PSN, 510-01 Satelindo, 510-08 Natrindo, 510-10 Telkomsel, 510-11 Excelcomindo, 510-21 Indosat-M3, and 510-28 Komselindo.

Some entries are legacy network-assignment names; they are deliberately labelled as such rather than treated as proof of an active consumer brand or service. Other codes frequently associated with Smartfren and 3 are not added to the verified list in this change because they do not appear in that current ITU table. Unknown PLMNs remain displayed as their numeric code; the application does not guess.

This is display-only identification. No Indonesian bundle mapping is added and no profile is written. Current source: ITU E.212 annex, Operational Bulletin 1353 (1 December 2026), cross-checked against the available ITU E.212 country allocation records.

## Implemented read-only diagnostics

The existing upstream `--diagnose` and `--report` flows are retained. The fork now uses the same PLMN label registry in:
- SIM identification output;
- per-SIM diagnostic headings;
- the serving-network field parsed from CommCenter logs.

Unknown PLMNs remain numeric. This is a display improvement only: it does not infer data availability, network registration, VoLTE entitlement, VoWiFi entitlement, or carrier provisioning from an operator name. Those states continue to come only from the existing device log signals and user-performed checks.

Regression coverage now includes known and unknown Indonesian SIM labels, serving-network labels, parsing of a 510-10 serving-network log line, and conservative diagnostic assessment. The assessment only reports explicit log evidence such as registration denial, missing registration, IMS voice state, feature flags, or a disconnected ePDG tunnel. Missing log fields are not treated as failures, and a data-session failure is never inferred from the data-mode field alone. No iPhone profile or carrier bundle is changed by these tests.

## Offline operator matrix mode

The CLI now exposes `--operator-matrix`. It prints a deterministic JSON reference table for the Indonesian MCC 510 entries without requiring an iPhone, pymobiledevice3, usbmuxd, or a device connection. Each row is explicitly marked `assignment_reference_only` and `bundle_support: not_verified`. The top-level output also states that network registration, voice, SMS, data, VoLTE, and VoWiFi still require real-device and carrier-side validation. This mode does not modify a device or claim service compatibility.

A regression test checks the exact seven registered entries, deterministic ordering, and the conservative evidence / bundle-support labels.

## Test policy

Report separately:
- upstream offline regression tests;
- new operator-data unit tests;
- static compilation and dependency checks;
- real-device tests, which require an owner-authorized iPhone and SIM and must never be implied by offline tests.

The tests have been committed, but no GitHub Actions run or commit status has been reported for the current branch head yet. They must not be described as passing until the workflow executes.
