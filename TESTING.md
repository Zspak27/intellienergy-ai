# IntelliEnergy AI — Test protocol and results register

Version scope: v1.0 prototype | Documentation review: 22 December 2026

Source basis: https://github.com/Zspak27/intellienergy-ai/blob/main/index.html. Static review only; runtime tests and applicant authorship are not established by this document.

Run against a recorded commit or local file hash. Record tester, date, browser, OS, actual output and screenshot/log reference. All runtime outcomes below are pending; static inspection is not a passed test.

| ID | Procedure | Expected result | Observed result |
|---|---|---|---|
| IE01 | Open simulation | Three initial simulated devices and synthetic label | Pending |
| IE02 | Register valid then duplicate ID | New record offline; duplicate rejected | Pending |
| IE03 | Inject anomaly after warm-up | Inspect anomaly log; random inputs mean outcome is not guaranteed | Pending |
| IE04 | Set threshold to zero and wait | Advisory threshold event on breach transition | Pending |
| IE05 | Switch to physical without gateway | No synthetic physical readings or savings projection | Pending |
| IE06 | Export each mode | Correct mode and four CSV columns | Pending |
| IE07 | Use authorised test gateway then stop it | Gateway failure marks devices offline | Pending |
| IE08 | Return stale or omitted device records | Check freshness; known design gap | Pending |
| IE09 | Compare forecast and energy to hand calculations | Matches documented formulas | Pending |

Tester: [blank]  
Date: [blank]  
Commit/hash: [blank]  
Independent reviewer: [blank]
