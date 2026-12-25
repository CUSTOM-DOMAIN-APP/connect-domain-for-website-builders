<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/media/customdomain-mark-dark.png"><img src=".github/media/customdomain-mark.png" alt="CustomDomain™" width="56"></picture></p>
<h1 align="center">Custom domains for website builders</h1>
<p align="center"><b>How a website builder lets its users publish on their own domain, with the CustomDomain™ widget or on your own.</b></p>
<p align="center"><a href="https://docs.customdomain.ai/docs/widget-sdk/overview"><img src="https://img.shields.io/badge/docs-the%20widget-1c1917?style=flat" alt="docs"></a> <a href="https://customdomain.ai/gh/website-builders"><img src="https://img.shields.io/badge/website-customdomain.ai-1c1917?style=flat" alt="website"></a> <a href="https://app.customdomain.ai/signup"><img src="https://img.shields.io/badge/sandbox-free%20for%20testing-1c1917?style=flat" alt="Sandbox is free for testing"></a> <a href="https://www.producthunt.com/products/custom-domain"><img src="https://img.shields.io/badge/Product%20Hunt-CustomDomain-1c1917?style=flat&logo=producthunt&logoColor=white" alt="Product Hunt"></a></p>
<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset=".github/media/widget-flow-dark.png"><img src=".github/media/widget-flow-light.png" alt="The CustomDomain™ widget: your user types their domain, signs in at their provider, and it goes live" width="860"></picture></p>

This repository explains how website builder platforms let their users publish on a domain
they own: the DNS records involved, how proof of control and TLS issuance actually
work, and how to build a connect flow a non-technical user can finish without a support
ticket. It is maintained by the team behind [CustomDomain™](https://customdomain.ai).

## The problem

A site builder's whole promise is that non-technical people can ship a real website. That
promise holds right up until the domain step, because DNS was never designed for them. The
user who reaches this step is your best user: they finished their site, they own a domain,
and they want their own name in the address bar. Then you ask them to log into a registrar
they touched once three years ago and copy record values character for character, trailing
dot included.

Three parties are involved and none of them can talk to each other. You know exactly which
records are needed and cannot write them. The DNS provider controls the zone and has no idea
what your platform needs. The user owns the domain, understands neither side, and is the
messenger. So your help center grows a page per registrar, your support team learns to ask
for a screenshot of the DNS settings as a reflex, and the users who give up stay on a
subdomain and churn harder than the ones who went live on their own brand.

## Who it's for

Website builders, page builders and no-code platforms where every tenant starts on a
platform subdomain and the real goal is their own name. E-commerce platforms with a
storefront per merchant, creator tools with a domain per creator, and agencies publishing
client sites hit the same wall at the same screen. If your product ends in a publish button,
the domain step is the last thing standing between a user and a site they are proud to send
to someone.

## In this guide

- [How site builders offer custom domains](docs/01-how-site-builders-offer-custom-domains.md): the subdomain-to-custom-domain model, routing, and wildcard versus per-domain TLS
- [The connect flow UX](docs/02-the-connect-flow-ux.md): error states, propagation honesty, and what a good in-product connect experience looks like
- [DNS records for site builders](docs/03-dns-records-for-site-builders.md): the exact records, the apex problem, and CNAME flattening
- [Scaling TLS for tenant domains](docs/04-scaling-tls-for-tenant-domains.md): on-demand issuance, renewal at scale, and tenant isolation
- [Integrating the connect flow](docs/05-integrating-the-connect-flow.md): the widget embed, the webhook contract, signature verification, and the connection state machine
- [When a customer leaves](docs/06-when-a-customer-leaves.md): offboarding, certificate release, and why a forgotten CNAME becomes a subdomain takeover

The guides are plain Markdown. Clone the repo, or read them on GitHub. They are MIT
licensed, so adapting any of it for your own help center needs no permission.

## Quickstart

The repo has no build step. To check the provider split the guides describe, call the public
census endpoint, which is the live source for it:

```bash
curl -s https://api.customdomain.ai/v1/providers/census \
  | jq '.count, (.providers | group_by(.mode) | map({(.[0].mode): length}) | add)'
# prints the provider count, then the count per mode
```

To run the flow the guides describe, mint a short-lived widget token on your server and open
the widget in your publish flow. The browser never sees an API key or client secret:

```js
// Your publish flow. npm install customdomain-js
import { customdomain } from "customdomain-js";

const { application_id, token } = await fetch("/api/widget-token", { method: "POST" })
  .then((r) => r.json());

customdomain.open({
  applicationId: application_id,
  token,
  domain: "mybakery.example",
  endUserRef: tenant.id,        // your id for this tenant, echoed back on the connection
  onSuccess: ({ domain, jobId }) => markTenantLive(tenant.id, domain, jobId),
  onError: (err) => report(err.code, err.message),
});
```

## How it works

Strip away the provider interfaces and a domain connection is four steps: DNS records point
the hostname at your platform, something proves the user controls the zone, an ACME
certificate is issued for the domain, and resolvers pick the change up as their cached
answers expire. Order matters. Prove control, then issue the certificate, then route traffic,
or you will eventually serve one customer's site on another person's domain.

What differs between platforms is who writes the records. There are three rails, and the
[provider census](https://api.customdomain.ai/v1/providers/census) lists every known DNS and registrar provider with the rail it sits on:

| Rail | Census `mode` | User effort |
|---|---|---|
| One-click OAuth | `oauth` | Signs in at their own provider and approves |
| One-click Domain Connect | `dc` | Approves the change at the provider itself |
| API token | `api` | Pastes one scoped token |
| Guided manual with automatic verification | `manual` | Copies the exact records shown |

Treat the browser callback as a UI signal and the webhook as the state change. The events a
site builder wires up are `connection.live`, `connection.failed`, `domain.record_missing`,
`domain.record_restored` and `connection.disconnected`. Signatures are HMAC-SHA256; the full
catalog and the state machine are in [Integrating the connect flow](docs/05-integrating-the-connect-flow.md).

## Next.js on Vercel, Caddy and Cloudflare for SaaS

Most site builders asking how to offer custom domains already run on one of three stacks, and each one
handles routing and TLS for customer hostnames well. None of them writes the record into the customer's DNS
zone, which is the step this guide is mostly about. What each one does, in its own vendor's terms:

**Next.js on Vercel.** Add each customer's domain to your project with the Vercel SDK
(`projectsAddProjectDomain`) or the REST API, show the customer the record Vercel reports for it (an `A`
record, `76.76.21.21` or the value on the domain's card, at the root; a `CNAME` for a subdomain), and Vercel
issues a certificate per domain. A domain already in use on another Vercel account also needs a `TXT` record,
which you check with `projectsVerifyProjectDomain`. The app itself maps the request's hostname to a tenant;
Vercel's [Next.js multi-tenant example](https://github.com/vercel/platforms) does it for tenant subdomains in
`proxy.ts`, and a customer's own domain is one more hostname to look up. Vercel's guide: [Configuring custom domains](https://vercel.com/docs/platforms/multi-tenant-platforms/configuring-domains).

**Caddy with on-demand TLS.** On servers you run, Caddy can issue a certificate for a hostname the first time
a TLS handshake asks for it. Restrict it with an `ask` endpoint: Caddy calls it with `?domain=` and issues
only on a `2xx`, so only domains in your database get certificates.

```caddyfile
{
	on_demand_tls {
		ask http://localhost:5555/domain-allowed
	}
}

https:// {
	tls {
		on_demand
	}
	reverse_proxy localhost:3000
}
```

Customers point a `CNAME` (or `A` records, at the root) at your servers. You run the servers, the `ask`
endpoint, shared certificate storage if you run more than one instance, and your share of the CA's rate
limits. Caddy's docs: [On-Demand TLS](https://caddyserver.com/docs/automatic-https#on-demand-tls).

**Cloudflare for SaaS.** Put your platform zone on Cloudflare, set a fallback origin, and create a custom
hostname per customer (`POST /zones/{zone_id}/custom_hostnames`). The customer adds a `CNAME` to your CNAME
target, for example `customers.yourplatform.com`, and Cloudflare validates the hostname and issues and renews
its certificate at the edge. A root domain needs a provider that can flatten a `CNAME` at the apex, or
Cloudflare's apex proxying, a paid Enterprise add-on. On the Free, Pro and Business plans 100 custom hostnames
are included and each additional one is $0.10 (the Cloudflare for SaaS plans page, read 2026-10-20). Cloudflare's
guide: [Getting started](https://developers.cloudflare.com/cloudflare-for-platforms/cloudflare-for-saas/start/getting-started/).

**Where CustomDomain™ fits.** Every option above still ends with your customer copying a record into a DNS
panel. CustomDomain™ is the part that writes it: it detects the customer's DNS provider, writes the records
through the provider where it can (by OAuth, Domain Connect or a scoped API token; the
[live provider list](https://api.customdomain.ai/v1/providers/census) says which), shows the exact records for the
others, and verifies them in public DNS. It can point domains
at its own edge, which terminates TLS and proxies to your origin (the Scale plan and up), or at your own
infrastructure on every plan: a Vercel project, your Caddy servers, or your Cloudflare for SaaS CNAME target,
which keeps issuing the certificates. If your customers are happy to paste records and you already run one of
the stacks above, you may not need it.

## Limitations

- This is documentation, not a library. Nothing here is installable, and the code blocks are
  illustrative extracts of the real SDK surface documented at [docs.customdomain.ai](https://docs.customdomain.ai/docs).
- Numbers age. Each one traces to a row in the facts block below. Check it before quoting it.

<!-- facts:start -->
## Facts and sources

Plan rows updated December 2026 with the pricing change; the REST API and MCP server rows were read from the live endpoints on 2026-12-25; the other rows were read on 2026-10-30. Every number in this README traces to a row here or to a source named
where it is used. If one does not, open an issue with the file and line.

| Fact | Value | Source |
|---|---|---|
| DNS providers known | See the live list | [`/v1/providers/census`](https://api.customdomain.ai/v1/providers/census) |
| Automatic path | Providers whose `mode` is `api` (scoped API key), `oauth` (provider sign-in) or `dc` (Domain Connect, one-click setup) | census `mode` |
| Exact records and provider steps | Providers whose `mode` is `manual` | census `mode` |
| Going live | No TXT ownership record. A domain goes `live` when every record resolves. Statuses: `pending`, `propagating`, `live`, `failed` | [Connections](https://docs.customdomain.ai/docs/concepts/connections) |
| HTTPS on the CustomDomain™ edge | Scale and up. On Core, domains point at your servers and you serve TLS | [`/v1/plans`](https://api.customdomain.ai/v1/plans) |
| Plans | Core $99 a month, includes 100 domains connected each month. Scale $899 a month, includes 1,000 a month. Enterprise by contract. No free trial on any plan. Past the included domains, connections are recorded and keep working | [`/v1/plans`](https://api.customdomain.ai/v1/plans) |
| REST API | 245 operations on 209 paths, OpenAPI 3.1.0 | [`/v1/openapi.json`](https://api.customdomain.ai/v1/openapi.json) |
| MCP server | `customdomain-mcp` 0.9.0, 29 tools: applications, API keys, widget tokens, webhooks, connection status and diagnosis, usage, members and the audit log | [`mcp.json`](https://mcp.customdomain.ai/.well-known/agent/mcp.json) |

Check the provider split yourself:

```sh
curl -s https://api.customdomain.ai/v1/providers/census \
  | python3 -c 'import json,sys,collections; d=json.load(sys.stdin); print(d["count"], collections.Counter(p["mode"] for p in d["providers"]))'
# prints the provider count, then the count per mode
```
<!-- facts:end -->

Corrections are welcome and the useful ones come with a source: see
[CONTRIBUTING.md](CONTRIBUTING.md).

## Related

- [customdomain-sdk](https://github.com/CUSTOM-DOMAIN-APP/customdomain-sdk): the browser SDK `customdomain-js` and the React wrapper `@customdomain/react` used in the publish flow above
- [connect-domain-for-agencies](https://github.com/CUSTOM-DOMAIN-APP/connect-domain-for-agencies): the field guide for agencies that publish client sites on a builder
- [awesome-custom-domains](https://github.com/CUSTOM-DOMAIN-APP/awesome-custom-domains): the curated list of the category, including the DIY building blocks

## Support and license

Problem framing draws on the [Domain Connect knowledge base](https://github.com/Domain-Connect/knowledge-base) (CC0 1.0).

Questions go to [GitHub Discussions](https://github.com/CUSTOM-DOMAIN-APP/docs/discussions) and corrections to
[this repository's issues](https://github.com/CUSTOM-DOMAIN-APP/connect-domain-for-website-builders/issues). Account and billing:
connect@customdomain.ai. Report security issues privately to security@customdomain.ai, never in a public issue
([policy](https://app.customdomain.ai/security)).

[MIT](./LICENSE). CustomDomain™ is a product of EverJust Company.
