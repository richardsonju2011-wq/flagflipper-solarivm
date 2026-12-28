# Diagnostic acceptance tests

These are proposed manual UI acceptance criteria, not executed tests.

Use synthetic device information only, without launching the kernel component.

| Input | Expected display |
| --- | --- |
| iPhone18,1 / 24B119 | iPhone 17 Pro; compatibility unverified; unsupported |
| Unknown model / unknown build | Unknown device; compatibility unverified |
| Missing build | Firmware build unavailable; compatibility unverified |

The diagnostic display must not change the existing authorization or target rejection behavior. Exported reports should omit serial numbers, account identifiers and other personal data. No privileged operations are required for these checks.
