# MFA Auth System

**A small, readable Python implementation of TOTP multi-factor authentication with QR enrolment, backup codes, rate limiting and audit logging.**

![Python](https://img.shields.io/badge/Python-3.8+-3776AB?style=flat-square&logo=python&logoColor=white)
![TOTP](https://img.shields.io/badge/RFC_6238-TOTP-2ea44f?style=flat-square)
![pyotp](https://img.shields.io/badge/lib-pyotp-informational?style=flat-square)

---

## Overview

This project shows how the "6-digit code from your authenticator app" works under the hood. It generates a TOTP secret, enrols it in Google Authenticator / Microsoft Authenticator through a QR code, verifies codes with clock-drift tolerance, and wraps verification in the controls a real login flow needs: rate limiting, backup codes and an audit trail.

## Features

| Feature | Implementation |
|---|---|
| TOTP codes (RFC 6238) | `pyotp.TOTP`, 30-second time step |
| QR code enrolment | `provisioning_uri()` rendered with `qrcode` → `qrcode.png` |
| Clock-drift tolerance | `valid_window = 1` (accepts the previous and next time step) |
| Brute-force protection | Sliding-window rate limiter: 5 attempts per 60 seconds |
| Backup / recovery codes | 5 single-use 8-character codes from a CSPRNG (`secrets`) |
| Audit logging | Successful, failed and rate-limited attempts written to `mfa_audit.log` |

## Getting started

```bash
git clone https://github.com/rajul97/MFA.git
cd MFA
pip install -r requirements.txt

# Optional: use your own secret instead of the demo one
export MFA_SECRET_KEY=$(python -c "import pyotp; print(pyotp.random_base32())")

python otp_generator.py   # creates qrcode.png — scan it with your authenticator app
python main.py            # interactive menu
```

```
MFA System Menu:
1. Generate OTP
2. Verify OTP
3. Show Backup Codes
4. Exit
```

## Project structure

```
MFA/
├── main.py            CLI menu tying everything together
├── otp_generator.py   TOTP generation + QR provisioning
├── otp_verifier.py    Code verification with drift window
├── rate_limiter.py    Sliding-window limiter
├── backup_codes.py    Recovery code generation
├── logger.py          Audit log (mfa_audit.log)
└── config.py          Secret, issuer, limits
```

## Security notes

This is a learning project, so the trade-offs are written down rather than hidden:

- **Secret storage.** The demo secret lives in `config.py` and can be overridden with `MFA_SECRET_KEY`. In production each user gets their own secret, stored encrypted (KMS / HSM), never in source code.
- **Backup codes** are generated with `secrets` but kept in memory; a real system stores only their hashes and marks each one used.
- **Rate limiting** is per process. A web service would key it by user and IP and store it in Redis.
- **Replay.** A verified code should be remembered for its time step so it cannot be used twice.

## Roadmap

- [ ] Per-user secrets in SQLite with hashed backup codes
- [ ] Flask login demo using this module as the second factor
- [ ] Unit tests for drift window and rate limiter
- [ ] WebAuthn / passkey comparison write-up

## References

- [RFC 6238: TOTP](https://datatracker.ietf.org/doc/html/rfc6238)
- [OWASP Multifactor Authentication Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Multifactor_Authentication_Cheat_Sheet.html)

---

**[Rajul Gupta](https://github.com/rajul97)** · MSc Cybersecurity, UWTSD London
