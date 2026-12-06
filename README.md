# xmip-core-authenticate-windows

Authenticate by a Windows account, inward: a user and password through the host's SSPI. A technology of [xmip-core-authenticate](https://github.com/xmip-io/xmip-core-authenticate).

- **Inward**, `WindowsAuthenticator` reads a `username` claim's name as an account — `CORP\alice`, `alice@corp.example`, or a bare `alice` in the configured domain, one account however written (`identify::UserPrincipalName`, ADR-0054) — and hands it with its `password` proof to the host's logon facility. A logon that holds proves the claim; `ERROR_LOGON_FAILURE` refuses it without saying whether the name or the password was wrong, as Windows does not; a disabled or locked-out account or an expired password is refused with Win32's name for it.
- **Outward**, nothing: a Kerberos ticket or an NTLM logon Xmip presents is `kerberos`'s or `ntlm`'s.

**Not built: the binding to SSPI.** The host facility is the `Logon` trait, and an authenticator given none refuses every logon, saying why, on every operating system, Windows included. `InProcess` is a security authority in the process, which the tests prove the path against. Calling Secur32 takes unsafe code, which ADR-0050's amendment of 2026-09-25 allows in one named file of the crate; none is written.

The module declares its mechanism, `windows` (`mechanism()`), so a Receive Location can say which verifier it takes. `xmip-service` does not link it (open problem 33).

## Verification

The included workflow is manual-only and calls the versioned shared workflow at
`xmip-io/.github@v1`.
