# Authentication

> **Outline, not written yet.** What this page should cover, what our research platform does today, and where to read more. The opinions still have to be written.

## What this should cover

- Authentication (who are you) versus authorization (what are you allowed to do)
- Storing passwords: hashing with [Argon2](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), never encryption, never plain text
- Sessions versus tokens, and what a [JWT](https://jwt.io/introduction) is and is not
- [OAuth 2.0 and OpenID Connect](https://openid.net/developers/how-connect-works/): signing in with Google or Microsoft instead of building it yourself
- API keys for machines, users for people
- Secrets management: `.env` files, secret stores, and rotating a key that leaked
- [Rate limiting](https://cheatsheetseries.owasp.org/cheatsheets/Denial_of_Service_Cheat_Sheet.html) and least privilege
- Writing a short [threat model](https://owasp.org/www-community/Threat_Modeling) before exposing something to the internet

## What our research platform does today

- Invite-only accounts: no public sign-up; a superuser provisions users, and a local-only route exists for development and tests (`docs/security/account-provisioning.md`)
- JWT access tokens through PyJWT, and passwords hashed with Argon2 or bcrypt through pwdlib
- Rate limiting with fastapi-limiter, backed by Redis
- A threat model and a security report in `docs/security/`

## Resources

- [FastAPI: Security](https://fastapi.tiangolo.com/tutorial/security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

[Back to the levels](../README.md#the-levels)
