# Account Regression Run — 2026-12-14

## Scope

17 official account TCs + source-derived edge candidates. This run follows `RULES.md`: third-party codes are `WAITING-INPUT`, not skipped. Every attempted case has named evidence.

## Current run results

| Case | Result | Evidence | Notes |
|---|---|---|---|
| TC2 email format | ✅ PASS | `full_tc02_invalid_email.png` | `Please enter a valid email address.` |
| TC2 disposable email | ✅ PASS | `full_tc02_disposable.png` | Disposable email error shown |
| TC3 valid password | ⚠️ FAIL in this regression | `full_tc02_password_ok.png` | `Password1234@K` returned `Error signing in. Please try again.`; previous run had passed, so environment/account state needs reconciliation |
| TC4 wrong password | ✅ PASS | `full_tc04_wrong_password.png` | Error state captured |
| TC5 request OTP | ✅ PARTIAL | `full_edge_otp_state.png` | OTP screen/code-sent state reached |
| TC6 correct OTP | ⏸ WAITING-INPUT | `full_edge_otp_state.png` | Need real code from `testuser20kiet@gmail.com`; `000000` did not complete this run |
| TC7 wrong OTP | ✅ PASS (previous run) | `auth_tc6_wrong_otp.png` | `Incorrect code. Please try again.` |
| TC8 Back invalidates old OTP | ⏸ WAITING-INPUT | `full_edge_otp_state.png` | Needs real emailed OTP to compare old/new code; source/runtime behavior not yet confirmed |
| TC9 Google login | ⏸ WAITING-INPUT | `full_tc09_10_social_buttons.png` | Requires Google/OAuth user input; automation browser was rejected by Google previously |
| TC10 Facebook login | 🟡 Button only | `full_tc09_10_social_buttons.png` | Facebook button is visible; full OAuth not run |
| Edge: OTP 10 wrong attempts | ⏸ NOT VERIFIED | `full_edge_otp_10_attempts.png` | Current run remained on ordinary incorrect-code state; do not claim lockout until a distinct max-attempt message is observed |
| Edge: OTP 10-minute expiry | ⏸ WAITING-INPUT | — | Needs a real emailed OTP and expiry-duration run |
| TC1 Create account | ⏸ WAITING-INPUT | `auth_tc1_after_otp.png` | New-account confirmation code required |
| TC11–13 signup/verify/resend | ⏸ WAITING-INPUT | — | Requires email link/code |
| TC14–15 reset/change password | ⏸ WAITING-INPUT | — | Requires reset email link |
| TC16 logout | ✅ PASS (previous run) | `auth_tc15_logged_out.png` | Logout redirect/message verified |
| TC17 guest order lookup | ⏸ WAITING-INPUT | `auth_tc16_guest_order.png` | Current staging flow requested a code; need that code to continue |

## Required user input

Please retrieve the latest OTP sent to `testuser20kiet@gmail.com` and paste it here. I will continue from the OTP screen and then run TC1/8/17 plus any email-gated signup/reset cases without restarting or skipping them.
