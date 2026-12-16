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
| TC6 correct OTP | ✅ PASS | `full_tc06_correct_otp_pass.png`, `run2_tc06_correct_otp.png`, `run3_otp_266945_result.png` | Fresh codes from `kiettest1401@gmail.com` reached `/dashboard` |
| TC7 wrong OTP | ✅ PASS (previous run) | `auth_tc6_wrong_otp.png` | `Incorrect code. Please try again.` |
| TC8 Back invalidates old OTP | 🟡 INCONCLUSIVE | `full_tc08_old_otp_result.png`, `full_tc08_new_otp_result.png` | Old code `246465` rejected and new code `775897` accepted, but old code was not captured immediately before/after Back; do not attribute rejection to Back |
| TC9 Google login | ⏸ WAITING-INPUT | `full_tc09_10_social_buttons.png` | Requires Google/OAuth user input; automation browser was rejected by Google previously |
| TC10 Facebook login | 🟡 Button only | `full_tc09_10_social_buttons.png` | Facebook button is visible; full OAuth not run |
| Edge: OTP 10 wrong attempts | 🟡 INCONCLUSIVE | `run3_edge_otp_10_wrong.png` | After 10 attempts the browser ended on the homepage; no distinct max-attempt message was captured, so lockout behavior is not confirmed |
| Edge: OTP 10-minute expiry | ⏸ WAITING-INPUT | — | Needs a real emailed OTP and expiry-duration run |
| TC1 Create account | ✅ PASS | `tc1_real_inserttext_result.png`, `tc1_real_cdp_000000_result.png` | Fresh alias `testuser20kiet+20261214d@gmail.com` reached "Confirm it's you"; real browser input + OTP `000000` → dashboard with the new alias. Earlier JS-injection run was invalid automation, not a product failure. |
| TC11 signup via referral + password | ⏸ WAITING-INPUT | `not yet captured` | Requires verification email; no run result yet |
| TC12 verify account email | ⏸ WAITING-INPUT | `full_tc12_waiting_email.png` pending | Requires verification link; no run result yet |
| TC13 resend verification link | ⏸ WAITING-INPUT | `full_tc13_waiting_email.png` pending | Requires mailbox delivery; no run result yet |
| TC14 request password reset | ⏸ WAITING-INPUT | `full_tc14_waiting_email.png` pending | Requires reset email; no run result yet |
| TC15 change password | ⏸ WAITING-INPUT | `full_tc15_waiting_email.png` pending | Requires reset link; no run result yet |
| TC16 logout | ✅ PASS (previous run) | `auth_tc15_logged_out.png` | Logout redirect/message verified |
| TC17 guest order lookup | ✅ PASS | `full_tc17_guest_lookup_result.png` | Email + `E5256B10` → `/reservations/view/679896`, confirmation `#E5256B10` displayed; no email code required in this run |

## Runtime discrepancy

- An earlier run on 2026-12-11 displayed `New code sent` after guest lookup; this run (2026-12-14) directly reached `/reservations/view/679896` with email + order ID and no code step. Treat the earlier observation as stale/variant behavior until reproduced.

## Edge candidate checklist

| Edge candidate | Status | Evidence/result |
|---|---|---|
| OTP wrong 10 times | ⏸ INCONCLUSIVE | `full_edge_otp_10_attempts.png`; no distinct lockout message observed |
| OTP expires after 10 minutes | ⏸ WAITING-INPUT | Requires a fresh real emailed OTP and timed run |
| Weak password rejected | ⏸ NOT RUN | Requires signup/reset path; no screenshot/result yet |
| Signup invalid email format | ⏸ NOT RUN | Source candidate only; runtime signup not completed |
| Reset unknown email | ⏸ NOT RUN | Requires reset flow; no screenshot/result yet |
| Social-only account reset | ⏸ NOT RUN | Requires a social-only test account |
| Unverified account password vs OTP login | ⏸ NOT RUN | Requires controlled unverified account |
| OTP-send rate limit | ⏸ NOT RUN | Requires repeated-send run; no result yet |
| Password-login throttling | ⏸ NOT RUN | Requires repeated failed-login run; no result yet |
| Guest access after logout | ⏸ NOT RUN | Requires guest lookup then logout and re-open reservation |
| Remember-me/session expiry | ⏸ NOT RUN | Requires controlled session-duration run |

## Required user input

Mailbox correction: existing-account OTP cases target `kiettest1401@gmail.com`. For a new-account TC1 run, use a never-before-created Gmail alias such as `testuser20kiet+<n>@gmail.com`; staging OTP `000000` is user-confirmed to work for both existing and new emails, and alias mail is delivered to the base mailbox.

The run was paused because the browser session was lost while waiting for input. It must resume only after a fresh OTP request in a fixed named session; old codes must not be reused.
