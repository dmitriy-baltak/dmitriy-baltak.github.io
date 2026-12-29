# Passkey vault for agents

Personal · since October 2026 · my role: designer and builder · private: no public source

My agents need my accounts to do real work, but any program on the Mac could read the passwords and keys they used. So no agent holds a secret: a vault in a locked account of its own keeps them, and signs in for an agent only after my passkey approves it. Now my agents sign in to the sites I approve, for as long as I choose, and the password never leaves the vault.

## What I did

- Moved the logins and my agent system’s own keys into one service that runs in a macOS account of its own, so the operating system, not a rule I wrote, keeps every agent session away from them.
- An agent asks for a login by name. My phone opens a page the vault builds from its own records, never from the agent’s words; I choose how long the login may be used and approve with Face ID.
- The vault signs in with a browser of its own and hands over only the signed-in session. When the time is up, it logs the site out.
- For a site it holds no password for, I sign in myself, in a live view of that browser on my phone.
- The system’s own keys moved in too: the vault’s SSH agent signs without handing out the key, and an endpoint inside the vault adds the API key to each call.
- Put the approval page on a domain of my own, after measuring that an agent session could take over a tailnet name and its certificate.
- Each stage was reviewed adversarially before it landed, and the security code is mutation-tested: a deliberately broken copy has to fail the tests.

## Result

Since the end of October my agents have signed in to sites as me, each time after my approval on my phone, and no agent session has held the password.

## Links

None: private repository.

Stack: passkeys (WebAuthn), macOS service accounts, Chrome for Testing, SSH agent, mutation testing

---
Sources for every claim: https://baltak.dev/run.md · https://baltak.dev/claims.json
Canonical: https://baltak.dev/work/passkey-vault/ · Updated: 2026-12-13
