# iPhone 17 Pro compatibility report

## User-reported observation
- Device: iPhone18,1 (iPhone 17 Pro)
- OS build: 24B119
- Application: FlagFlipper / Terminus nightly
- Observed message: unsupported exact target
- Observed status: KRW_API FAIL status=-4

## Expected behavior
An unsupported device should receive a clear diagnostic and exit without attempting privileged operations.

## Current assessment
The upstream README does not list this exact device/build pair as tested. Compatibility is unverified. The observed rejection is consistent with the documented fail-closed behavior, not evidence of a defect in that protection.

## Safety and scope
No exploit changes, device profile changes, privileged operations, or hardware tests are included in this report. Do not substitute another device's profile. Preserve the existing rejection behavior. No claim of jailbreak compatibility is made.

## Maintainer question
Is this exact device/build combination officially supported or planned for a future release?
