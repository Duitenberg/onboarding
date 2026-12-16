# Authentication

As soon as your project is reachable by someone other than you, you need to know two things about every request: who is making it, and what they are allowed to do. The first one is authentication, the second one is authorization. They are often mixed up, and most of the security mistakes I see come from treating them as one thing.

- **Authentication:** who are you? Signing in, checking a password, validating a token.
- **Authorization:** what are you allowed to do? Admin-only pages, who can delete a report, which data a user can see.

## Do not build sign-in yourself if you can avoid it

My first rule: if a platform can do the sign-in for you, let it. Building your own login means storing passwords, resetting passwords, rate limiting login attempts, handling expired sessions, and getting all of that right forever. Every one of those is a place where you can mess up, and the person who pays for it is your user.

Most of the time you can put sign-in in front of your app instead of inside it:

- [OpenID Connect](https://openid.net/developers/how-connect-works/) (OIDC) through Google, Microsoft or GitHub, so users sign in with an account they already have
- a sign-in layer from your hosting platform, like [Easy Auth on Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication) or [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/)
- a hosted auth service, when you need more control

With that setup, the platform tells your app who the user is, and your own code only has to do the authorization part. That split is something I really like: the hard and boring part is done by people who do nothing else, and your code stays small.

## If you do build it

Sometimes you do need your own accounts. Our research platform has them, because it started from the [FastAPI full-stack template](https://github.com/fastapi/full-stack-fastapi-template). Then a few things are not optional.

**Hash passwords, never encrypt them.** A hash cannot be turned back into the password, encryption can. Use a slow hash made for passwords, like [Argon2](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html), and let a library do it:

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()  # Argon2

stored = password_hash.hash(password)
is_valid = password_hash.verify(password, stored)
```

**Know what a token is.** A [JWT](https://jwt.io/introduction) is signed, not encrypted. Anyone who has the token can read what is inside it, so never put anything secret in it. Keep access tokens short-lived, and make sure your code actually checks the signature and the expiry, instead of only decoding it.

**Rate limit everything around login.** Sign-in, password recovery and password reset are the endpoints people will try to brute force. Our platform limits them per client through Redis.

**Decide who can make an account.** Our research platform is invite-only: there is no public sign-up, and an admin creates accounts. Opening up sign-up later is a security decision, not a small UI change, so it gets its own document and its own tests.

## Authorization lives in one place

Once you know who the user is, every route has to decide what that user may do. The mistake is checking it inside every route by hand. It works for the first ten routes, and then someone adds the eleventh and forgets.

```python
# no: every route checks the role itself, and one day someone forgets
@router.delete("/reports/{report_id}")
def delete_report(report_id: UUID, user: CurrentUser) -> None:
    if user.role != "admin":
        raise HTTPException(status_code=403)
    ...

# yes: the rule lives in one place, and the route declares what it needs
def require_role(role: Role) -> Callable[[CurrentUser], User]:
    def check_role(user: CurrentUser) -> User:
        if role not in user.roles:
            raise HTTPException(status_code=403, detail="Not allowed")
        return user

    return check_role


@router.delete("/reports/{report_id}", dependencies=[Depends(require_role(Role.ADMIN))])
def delete_report(report_id: UUID) -> None:
    ...
```

A few rules I keep for this:

- **Deny by default.** A user without a role can do nothing, not everything.
- **Store roles in your own database**, not in the token, so you can take a role away without waiting for a token to expire.
- **Test it like a feature.** For every protected route, one test where the right user gets in and one where the wrong user gets a 403. These are some of the most valuable tests you can write, because a broken role check does not crash anything. It just quietly lets people in.

## Machines are not users

Scripts, workers and other services also call your API. Do not give them a user account with a password.

- For machines you own, prefer an identity from the platform over a stored key: [managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) on Azure, or [OIDC from GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect) to your cloud. Nothing to leak, nothing to rotate.
- When you do need an API key, give it the smallest scope that works, store only a hash of it, and make it easy to revoke.

## Secrets

A secret is anything that gives access: passwords, API keys, tokens, connection strings.

- They never go in Git. Not in the code, not in a config file, not "just for now". Once a secret is in the history, it is leaked, even if you delete it in the next commit. Rotate it.
- Locally they live in `.env`, which is in `.gitignore`. Your `.env.example` lists the names, never the values.
- In production they live in a secret store, like [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) for CI or a key vault for your app, and your app reads them as environment variables.
- Your repository declares which secrets the app needs; the values are supplied separately by whoever owns them. That way a pull request can ask for an integration without anyone ever pasting a key into it.

## Threat models

Before I expose something to the internet, I write a short [threat model](https://owasp.org/www-community/Threat_Modeling): what is valuable in this app, who would want it, and how they would get it. It does not have to be long. Our research platform has one in `docs/security/`. Half an hour of thinking like an attacker is a lot cheaper than finding out the hard way.

## Further reading

- [FastAPI: Security](https://fastapi.tiangolo.com/tutorial/security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), especially the ones on authentication, passwords and secrets
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

[Back to the levels](../README.md#the-levels)
