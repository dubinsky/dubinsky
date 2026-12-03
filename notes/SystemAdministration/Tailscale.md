---
tags:
  - sysadmin
---
The tailnet is `podval.org`.
MagicDNS is `tailc87f26.ts.net`.
Web UIs stay on the tailnet with `tailscale serve`.
The house rule is no Tailscale Funnel.

## Nodes

LXC 106 `homelab-tailscale` on [[ProxMox]] is the subnet router and the SSH jump host.
It advertises the house LAN, `192.168.1.0/24`.
That route is what my own machines use when they are off the LAN.
The desktop stays on the LAN, so it does not accept the route.
SSH from the desktop to Proxmox uses the cable.
Accepting the route on the desktop sent `192.168.1.0/24` out Tailscale even while the machine was on that LAN.
It is not an exit node, and Tailscale SSH is off, so admin login stays normal SSH plus the [[YubiKey]].
An assistant does not get the LAN through that route.
See [[Grok Bot Access]].

[[eScriptorium]] and [[Gramps]] each run their own Tailscale node, with `--accept-dns=false`, so LAN DNS stays the
gateway.
`tailscale serve` on those nodes is tailnet-only.
On [[eScriptorium]] it proxies to `127.0.0.1:8080` (https://escriptorium.tailc87f26.ts.net).
On [[Gramps]] it proxies to `127.0.0.1:5000` (https://gramps.tailc87f26.ts.net).
Funnel is off on both.

## No Funnel

`tailscale serve` publishes a name to the tailnet.
`tailscale funnel`, one command on the node, publishes that same name to the whole Internet.
The certificate is valid.
Nothing changes on the router.

That is not how this house publishes something private.
Funnel has no auth layer in front of the app, so the app's own login is the only gate.
The public name is on `tailc87f26.ts.net`, so the tailnet's MagicDNS name is on the Internet.
Traffic goes through Tailscale's relay, and that path has bandwidth limits.
Funnel only serves ports 443, 8443, and 10000.
There is no WAF and no rate limiting.

Funnel is acceptable only for throwaway or already-public content.
Anything with data on living people stays off it. [[Gramps]] is the case written down.
See [[Gramps#Internet access (not enabled)]].

## Cloudflare Tunnel

The other way to publish a homelab web app is a Cloudflare Tunnel.
`cloudflared` runs in the container and dials out, so the router still has no new open port.
The name is one I own, such as `gramps.podval.org`, not the tailnet's `ts.net` name.
DNS and Cloudflare Access would be the Cloud Infrastructure bot's Cloudflare account.
I would run `pulumi up` on this desktop.
The bot does not.
See [[Cloud Infrastructure]] and [[Domains]].

Access can sit in front: an email one-time code, or a Google login, and an allow-list of people.
A stranger then never reaches the app's login.
The same front can do WAF and rate limiting.

Cloudflare terminates TLS and sees the traffic.
`cloudflared` is another daemon, and the service then depends on Cloudflare.
The config is split between the Cloudflare dashboard and Pulumi.

For a private app, Tunnel plus Access is the cleaner and safer of the two.
Funnel is the short path only when the content is already meant to be public.

## What was removed

LXC 104 (`cloudflared`) was the Cloudflare Tunnel container.
It was destroyed 2026-09-16.
LXC 103 (`cloudflare-ddns`) updated a Cloudflare A record.
Nothing used it.
It was destroyed 2026-11-18.
Do not recreate either container.
Remote SSH is this tailnet, not a tunnel and not a port forward.
See [[Domains]] and [[ProxMox]].

LXC 108 was the cloud-infrastructure container, destroyed 2026-11-18.
The ID is now [[Gramps]].
The bot runs on its own computer.
See [[Cloud Infrastructure]].
