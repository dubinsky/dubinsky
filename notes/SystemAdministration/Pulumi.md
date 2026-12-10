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
A push to infra `master` runs `pulumi up`.
I run refresh, import, and state surgery on this desktop.
See [[Cloud Infrastructure]].

## Cloudflare Zero Trust

The library can put a homelab web app behind Cloudflare Zero Trust.
The types are `RemoteTunnel`, `SelfHostedAccess`, `GoogleAccessIdentityProvider`, and `GoogleOAuthClient`.

`podval-infra`, stack `dev`, on the Podval Cloudflare account and the zone `podval.org`, publishes [[Gramps]] at
`gramps.podval.org` this way.
It was applied on 2026-12-05.
I verified it end to end on 2026-12-06.
`cloudflared` runs on the Gramps guest.
See [[Gramps]], [[Domains]], and [[Tailscale]].

The tunnel is named `gramps`.
It is remotely managed (`configSrc` `cloudflare`), so the connector has no local ingress file.
The tunnel secret is 32 bytes from `RandomBytes`.
The program builds the run token locally and exports it as `cloudflaredGrampsToken`.
It does not call Cloudflare's token endpoint.

Ingress sends `gramps.podval.org` to `http://127.0.0.1:5000` with `httpHostHeader` set to that hostname, then a
catch-all `http_status:404`.
The origin sees the public Host, so the Gramps Google callback keeps its host.
DNS is a proxied CNAME `gramps` to `<tunnel>.cfargotunnel.com`.

The Access application is named `gramps`.
It is self-hosted.
The session duration in code is `24h`.
`autoRedirectToIdentity` is on, and the only allowed identity provider is Google, so login goes straight to Google.
The allow policy is the reusable policy `allow-emails`.
It is one email include per address.
The list starts with me.
The one-time PIN identity provider stays on the account.

That `24h` is the application session.
The Zero Trust organization has its own session length.
Gramps has a third, in its own config.
See [[Gramps#Internet access]].

Cloudflare provider `6.20.0` fails to plan an Access application whose `allowed_idps` points at an identity provider
created in the same run.
Apply the identity provider first:

```shell
pulumi stack --show-urns
pulumi up --target '<identity provider URN>'
```

The Pulumi name is `accessIdentityProvider:Google`.
Besom then errors on the outputs of the resources it skipped.
That error is harmless.
The provider warns that an Access application cannot be destroyed through Terraform.

The Podval token grants for this are in [[Domains#API tokens]].

## Google OAuth clients

Pulumi cannot create a Google OAuth web client.
Google shut down the IAP OAuth Admin API in March 2026.
The IAM OAuth client is for workforce identity.
A Google Auth Platform web client, type Web application, is a console step.

The clients are a one-time step in the Google Auth Platform console of the GCP project.

- Consent screen.
  Scopes are `openid`, `email`, and `profile`.
  While the app is in Testing, each allowed Google account is a test user.
  Audience is External when a relative uses an address outside the Workspace.
- Web client `Cloudflare Access`.
  The redirect is `https://<team>.cloudflareaccess.com/cdn-cgi/access/callback`.
  One client covers every Access application in the account.
- Web client `Gramps Web`.
  The redirect is `https://gramps.podval.org/api/oidc/callback/google`.
  That client is for this host.

`GoogleOAuthClient(name)` reads secret stack config `googleOAuth:<name>ClientId` and `googleOAuth:<name>ClientSecret`.
The names in `podval-infra` are `cloudflareAccess` and `gramps`.
`GoogleOAuthClient("cloudflareAccess")` feeds the Access Google identity provider.
`GoogleOAuthClient("gramps")` is what the stack exports for Gramps.

Ids and secrets go in with `pulumi config set --secret`:

```shell
pulumi config set --secret googleOAuth:cloudflareAccessClientId '<id>'
pulumi config set --secret googleOAuth:cloudflareAccessClientSecret '<secret>'
pulumi config set --secret googleOAuth:grampsClientId '<id>'
pulumi config set --secret googleOAuth:grampsClientSecret '<secret>'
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

The connector token and the Gramps OIDC values go into a mode 600 file.
Do not echo them.

```shell
pulumi stack output --show-secrets cloudflaredGrampsToken > cloudflared-gramps.token
chmod 600 cloudflared-gramps.token
```

`grampsGoogleClientId` and `grampsGoogleClientSecret` are retrieved the same way.

Stack secrets use the passphrase provider.
The passphrase is empty.
Moving them to GCP KMS is [dubinsky/podval-infra#7](https://github.com/dubinsky/podval-infra/issues/7).
That issue gives `terraform@` a standing encrypt and decrypt grant, and `grok-bot` a decrypt grant for preview.
It does not ask before a decrypt.
It does not make a credential stored in GitHub Actions safer.
See [[Cloud Infrastructure#Apply]].

After a `pulumi up` that includes this library, and again after any key rotation, I regenerate each org's
`~/<Org>/Keys/grok-bot-<org>-infra.json` from `grokBotKey`.
The bot uses that file for read-only preview.
It does not produce the file.
See [[Cloud Infrastructure]].
