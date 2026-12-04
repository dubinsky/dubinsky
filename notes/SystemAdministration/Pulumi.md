---
post-title: bootstrapping-terraform-google-organization
tags: [pulumi, terraform, gcp]
post: true
date: '2023-07-07'
---

This started as a blog post, but I now think it deserves a repository of its own:
[github.com/dubinsky/pulumi](https://github.com/dubinsky/pulumi).

Three organizations consume that library from their `infra` repositories: Podval (`~/Podval/infra`), OpenTorah (`~/OpenTorah/infra`),
CognoMath (`~/CognoMath/infra`).
Domain/DNS current state: [[Domains]].
The Cloud Infrastructure Grok Bot runs `pulumi preview` on its own computer.
I run `pulumi up`, refresh, import, and state surgery on this desktop.
See [[Cloud Infrastructure]].

## Cloudflare Zero Trust

The library can put a homelab web app behind Cloudflare Zero Trust.

- A remotely-managed Tunnel. Pulumi generates the secret. The run token is built locally.
- Proxied DNS to that tunnel.
- A self-hosted Access application: a Google identity provider, an email allow-list policy, and a session duration.
- Google OAuth client ids and secrets, from secret stack config.

`podval-infra` publishes [[Gramps]] at `gramps.podval.org` this way.
`cloudflared` runs on the Gramps guest.
Relatives sign in with Google.
The allow list starts with me.
Sessions last 24 hours.
It is not applied.
I have not approved the extra Cloudflare token permissions.
There has been no `pulumi up` for this.
See [[Gramps]], [[Domains]], and [[Tailscale]].

## Google OAuth clients

Pulumi cannot create a Google OAuth web client.
Google shut down the IAP OAuth Admin API in March 2026.
The IAM OAuth client is for workforce identity.
A Google Auth Platform web client is a console step.

The clients are a one-time step in the Google Auth Platform console.

- Consent screen. Scopes are `openid`, `email`, and `profile`. While the app is in Testing, each allowed Google
  account is a test user. Audience is External when a relative uses an address outside the Workspace.
- A web client for Cloudflare Access. The redirect is the team domain `/cdn-cgi/access/callback`.
- A web client for Gramps Web. The redirect is `https://gramps.podval.org/api/oidc/callback/google`.

Ids and secrets go in with `pulumi config set --secret`:

```shell
pulumi config set --secret googleOAuth:accessClientId '<id>'
pulumi config set --secret googleOAuth:accessClientSecret '<secret>'
pulumi config set --secret googleOAuth:appClientId '<id>'
pulumi config set --secret googleOAuth:appClientSecret '<secret>'
```

`--secret` keeps the values out of `Pulumi.dev.yaml` as plaintext.

## Secrets

Secrets are secret stack outputs.
The program no longer writes a sibling `Keys/` directory, and `KeyFile` is gone.
`pulumi preview` and `pulumi up` print `[secret]`.
The value is printed only by name:

```shell
pulumi stack output --show-secrets <name> > <file>
```

| Output | Where |
|---|---|
| `grokBotKey` | each stack |
| `cloudflaredGrampsToken` | `podval-infra` |
| `grampsGoogleClientId`, `grampsGoogleClientSecret` | `podval-infra` |

After a `pulumi up` that includes this library, and again after any key rotation, I regenerate each org's
`~/<Org>/Keys/grok-bot-<org>-infra.json` from `grokBotKey`.
The bot uses that file for read-only preview.
It does not produce the file.
See [[Cloud Infrastructure]].
