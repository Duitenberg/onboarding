# Authentication

As soon as your project can be reached by anyone other than you, it needs to know two things about every request: who is making it, and what they are allowed to do. Those are two different problems with two different names, and a lot of security mistakes come from mixing them up.

- **Authentication** answers "who are you?" Signing in, checking a password, validating a token.
- **Authorization** answers "what are you allowed to do?" Which pages you can open, which data you can see, whether you can delete a report.

A user can be perfectly authenticated (we know exactly who they are) and still not be authorized to do what they are trying to do. Keeping the two apart in your head, and in your code, makes both of them easier to get right.

## Let someone else do the sign-in

If a platform can handle sign-in for you, let it. It sounds lazy, but there is a good reason. Building your own login means storing passwords safely, handling password resets, limiting login attempts, expiring sessions, and keeping all of that right as long as the app exists. Every one of those is a place where a mistake leaks your users' accounts, and the people who pay for that mistake are your users, not you.

Most of the time you can put sign-in in front of your app instead of building it inside:

- **[OpenID Connect](https://openid.net/developers/how-connect-works/)** (OIDC) lets users sign in with an account they already have, at Google, Microsoft or GitHub. Your app never sees their password; it gets a signed statement from the provider saying who the user is.
- **A sign-in layer from your hosting platform**, like [Easy Auth on Azure Container Apps](https://learn.microsoft.com/en-us/azure/container-apps/authentication) or [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/), puts that sign-in in front of every request before it even reaches your code.

With that setup, the platform tells your app who the user is, and your own code only has to handle authorization. That split is something I really like: the hard and boring part is done by people who do nothing else all day, and your own code stays small enough to actually understand.

## When you do build it yourself

Sometimes you need your own accounts anyway. Our research platform has them, because we wanted to create accounts and integrations freely, without depending on an external platform. We host it on our own hardware, and the whole thing has to run on one machine or virtual machine through Docker Compose, which limits how much you can lean on external sign-in services. If you build it yourself, a few things are not optional, and it helps to know why.

### Hash passwords, never store them

Your database will leak one day, or at least you have to build as if it will. If it contains passwords, every user's account is compromised immediately, and because people reuse passwords, so are their accounts everywhere else.

So you never store the password itself, and you do not encrypt it either: encryption can be reversed by anyone who gets the key. You store a hash, a one-way function of the password. When someone logs in, you hash what they typed and compare it with the stored hash. Use a hash that was made for passwords and is deliberately slow, like [Argon2](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html). Slow sounds wrong, but it is the point: checking one login in 50 ms does not bother a user, while trying billions of guessed passwords against a leaked hash becomes impossibly expensive for an attacker. Let a library do it, never write this yourself:

```python
from pwdlib import PasswordHash

password_hash = PasswordHash.recommended()  # Argon2

stored = password_hash.hash(password)
is_valid = password_hash.verify(password, stored)
```

### Know what a token actually is

After signing in, the user usually gets a token that they send along with every request, often a [JWT](https://jwt.io/introduction). The most common misunderstanding: a JWT is signed, not encrypted. The signature proves that your server created the token and that nobody changed it, but anyone who has the token can read everything inside it. So never put anything secret in it.

Two other things follow from how tokens work. Keep them short-lived: a token stays valid until it expires, even if you delete the user, so a stolen token that lives for a month is a month of access. And make sure your code actually verifies the signature and the expiry, instead of only decoding the token. A decoded but unverified token is just text the client sent you.

### Rate limit the login

Sign-in, password recovery and password reset are the endpoints people will try to brute force, simply by trying many passwords or many email addresses. Limiting how many attempts one client can make per minute turns an attack that takes an hour into one that takes years. Our platform limits these endpoints per client through Redis.

### Decide who can make an account

Public sign-up means anyone on the internet can get into your app and use whatever it offers, including whatever it costs you, like AI tokens. Our research platform is invite-only: an admin creates accounts, and there is no public sign-up. Opening sign-up later is a security decision, not a small UI change.

## Authorization lives in one place

Once you know who the user is, every route has to decide what that user may do. The easy mistake is checking it by hand inside every route. That works for the first ten routes. Then someone adds the eleventh, forgets the check, and nothing tells them, because a missing check does not crash anything. It just lets everyone in.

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

With the second version, the rule is written once, and every route shows at a glance what it requires. A few more things I keep in mind:

- **Deny by default.** A user without a role can do nothing, not everything. If you forget to give someone access, they ask for it. If you forget to take it away, nobody notices.
- **Store roles in your own database**, not inside the token. Then taking a role away works immediately, instead of whenever the token happens to expire.
- **Test it like a feature.** For every protected route, write one test where the right user gets in and one where the wrong user gets a 403. These are some of the most valuable tests you can have, because broken authorization never shows up as an error. It shows up as someone seeing data they should not.

## Machines are not users

Scripts, background workers and other services also call your APIs. Do not give them a user account with a password, because that password then has to be stored somewhere, copied around, and eventually leaked.

When the machine runs on infrastructure you control, prefer an identity from the platform over a stored key. [Managed identities](https://learn.microsoft.com/en-us/entra/identity/managed-identities-azure-resources/overview) on Azure, or [OIDC from GitHub Actions](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/about-security-hardening-with-openid-connect) to your cloud, let the platform vouch for the machine with short-lived tokens. There is no key that can leak, and nothing to rotate.

When you do need an API key, give it the smallest scope that works, so a leaked key can do as little as possible. Store only a hash of it, for the same reason as passwords, and make it easy to revoke one key without breaking everything else.

## Secrets

The first thing about secrets is that they should never go into Git, not inside the code and not in a config file. Once a secret is inside your code, it does not just exist in the current version of the code. It stays in the Git history forever. If the code or a config file is ever leaked in some way, whoever has it instantly has a secret with access to your infrastructure, even if you deleted it in a later version. That means a key that has been committed always, always needs to be rotated.

A secret usually lives in two places. In your local working environment, it lives in the `.env` file, which is part of your `.gitignore`, so you don't accidentally commit it. Your `.env.example` lists which secrets exist, without their values. In production, it usually lives in a secret store, like [GitHub Actions secrets](https://docs.github.com/en/actions/security-for-github-actions/security-guides/using-secrets-in-github-actions) or a key vault, and your app reads it as an environment variable.

One step further: let your repository declare which secrets the app needs, by name, and let whoever owns the secret put the value in the secret store. Then a pull request can ask for a new integration without anyone ever pasting a key into it.

## Threat models

Before exposing something to the internet, it is worth writing a short [threat model](https://owasp.org/www-community/Threat_Modeling): what is valuable in this app, who would want it, and how they would try to get it. It does not have to be long, half a page is fine. The point is to think like an attacker for half an hour, because the questions it raises ("what happens if someone signs up a thousand accounts?") are much cheaper to answer before launch than after.

## Further reading

- [FastAPI: Security](https://fastapi.tiangolo.com/tutorial/security/)
- [OWASP Cheat Sheet Series](https://cheatsheetseries.owasp.org/), especially the ones on authentication, passwords and secrets
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

---

[Back to the levels](../README.md#the-levels)
