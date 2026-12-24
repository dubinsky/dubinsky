---
post-title: bootstrapping-terraform-google-organization
tags: [pulumi, terraform, gcp]
post: true
date: '2023-07-07'
---

The library is [github.com/dubinsky/pulumi](https://github.com/dubinsky/pulumi).
Tunnel, Access, and Google OAuth details are in that repository's README.

Three organizations consume that library from their `infra` repositories: Podval (`~/Podval/infra`), OpenTorah (`~/OpenTorah/infra`),
CognoMath (`~/CognoMath/infra`).
Domain/DNS current state: [[Domains]].
See [[Cloud Infrastructure]].

## Cloudflare Zero Trust

`podval-infra`, stack `dev`, on the Podval Cloudflare account and the zone `podval.org`, publishes [[Gramps]] at
`gramps.podval.org`.
It was applied on 2026-12-05.
I verified it end to end on 2026-12-06.
`cloudflared` runs on the Gramps guest and forwards to port 5000.
The Access allow list starts with me.
See [[Gramps]], [[Domains]], and [[Tailscale]].

The Podval token grants for this are in [[Domains#API tokens]].

## Google OAuth clients

The clients are a one-time step in the Google Auth Platform console of the GCP project.

- Web client `Cloudflare Access`.
  The redirect is `https://<team>.cloudflareaccess.com/cdn-cgi/access/callback`.
  One client covers every Access application in the account.
- Web client `Gramps Web`.
  The redirect is `https://gramps.podval.org/api/oidc/callback/google`.
  That client is for this host.

The names in `podval-infra` are `cloudflareAccess` and `gramps`.

## Secrets

| Output | Where |
|---|---|
| `grokBotKey` | each stack |
| `cloudflaredGrampsToken` | `podval-infra` |
| `grampsGoogleClientId`, `grampsGoogleClientSecret` | `podval-infra` |

The connector token and the Gramps OIDC values go into a mode 600 file.
Do not echo them.

Stack secrets use the passphrase provider.
The passphrase is empty.
Moving them to GCP KMS is [dubinsky/podval-infra#7](https://github.com/dubinsky/podval-infra/issues/7).
See [[Cloud Infrastructure#Apply]].
