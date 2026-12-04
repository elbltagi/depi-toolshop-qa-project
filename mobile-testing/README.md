# 08 - Mobile Testing

Mobile testing was carried out on a different application from the rest of this
project. The web testing targets Toolshop; the mobile testing targets the
**Swag Labs Mobile App** (`com.swaglabsmobileapp`) v2.7.1, run on an Android
emulator (Pixel 7 AVD, Android 13). Reported 11 November 2026.

## The run in numbers

| | |
|---|---|
| Modules | 4 |
| Test cases written | 159 |
| Executed | 137 (86.2%) |
| Passed | 113 |
| Failed | 24 |
| Blocked | 22 |
| Pass rate of executed cases | 82.5% |
| Defects logged | 35 (9 high, 14 medium, 12 low) |

The four modules are Login (MOB-01), Home Page (MOB-02), Product Page (MOB-03)
and Cart and Checkout (MOB-04).

## What is in this folder

- `Test Cases/` - four Excel workbooks, one per module, with steps, expected
  result, actual result and verdict.
- `Bug Report/` - four bug reports as PDF, one per module.
- `Test Summary Reports/` - four summary reports, Word and PDF.
