---
layout: post
title: "Indonesia's Internet Hygiene in Numbers: What I Found Scanning .id Domains in 2026"
date: 2026-12-05
tags: [security, dns, email, tls, indonesia]
---

![Cover: Indonesia's Internet Hygiene in Numbers](/assets/cover-id-hygiene.png)

Between 24 October and 13 November 2026 I ran four small measurements and wrote each one up on dev.to. Three of them looked at Indonesian .id domains taken from the Tranco GQ32K list: email spoofing protection, certificate lifetimes, and who receives mail for whom. The fourth looked at the trust stores inside 30 popular Docker images after the eMudhra CA incident.

This page puts the headline numbers in one place. The full method, tables and caveats are in each linked post. One caveat applies to all three domain studies: Tranco ranks popular domains, so the samples lean towards bigger, better known organisations.

![Bar chart of the headline percentages from the four scans](/assets/id-hygiene-chart.png)

## Email spoofing: DMARC on 4,437 domains

On 25 October 2026 I sent DNS queries for 4,573 .id domains and nothing else. After removing the ones that did not exist or kept failing, 4,437 were left. I counted a domain as spoofable if it has no valid DMARC record or a policy of `p=none`, because in both cases the owner has not asked receivers to block forged mail.

3,301 of the 4,437 (74.4%) were spoofable by that definition. go.id did best and was still at 222 of 469 (47.3%). Universities were at 84.2% and schools at 91.7%.

Of the go.id domains, 135 sit at `p=none`, and 97 of those already send aggregate reports to an `rua` address. Someone started the rollout and stopped at the monitoring step. Only 54 go.id domains (11.5%) have the strict setup of `p=reject` at 100% plus SPF `-all`.

Domains that send no mail were the weakest group. Of 929 domains without an MX record, only 40 publish the records that say nothing legitimate ever comes from them. In go.id, 19 domains have no MX and none of them is locked down.

Full post: [I Checked DMARC on 4,437 Indonesian .id Domains. 47% of go.id Can Still Be Spoofed](https://dev.to/kielltampubolon/i-checked-dmarc-on-4437-indonesian-id-domains-47-of-goid-can-still-be-spoofed-1hja)

## Certificate lifetimes: 520 sites before the 64-day change

Let's Encrypt moves its default certificate lifetime from 90 to 64 days on 10 February 2027. On 15 March 2027 the CA/Browser Forum cap for every public TLS certificate drops from 200 days to 100. On 25 October 2026 I scanned 520 top .id domains to see how ready they are.

477 answered over HTTPS. 270 of them (56.6%) used certificates of 90 days or less, which almost always means automated renewal. 190 (39.8%) used certificates of 198 days or more, the kind people usually buy once and install by hand. In go.id it was 61 of 81 sites (75%), and only 8 of those 81 used Let's Encrypt.

The Let's Encrypt users looked ready. All 118 of their certificates were 90-day certificates, the median age of the 117 still valid was 30.5 days, and only 1 was older than 60 days.

Manual installs already show problems. 24 sites failed verification, 9 of them because of an incomplete chain, and 7 of those 9 were on long-lived certificates. Of the 190 long-lived certificates, 144 expire before 15 March 2027, so their owners get one more 200-day purchase before the 100-day cap applies.

Full post: [Let's Encrypt Is Going to 64 Days. I Checked 520 .id Sites. 3 in 4 go.id Sites Still Run Long-Lived Certificates](https://dev.to/kielltampubolon/lets-encrypt-is-going-to-64-days-i-checked-520-id-sites-3-in-4-goid-sites-still-run-long-lived-2glb)

## Mail dependency: who was hit by the Microsoft 365 outage

The Exchange Online outage started at 23:17 WIB on Thursday 12 November and was still open when offices opened on Friday. That morning, from 09:04 to 09:06 WIB, I checked the MX records of the same 4,573 domains. 3,499 had a working MX.

305 of them (8.7%) receive mail first through Microsoft 365, against 1,063 (30.4%) on Google Workspace and 1,646 (47.0%) on their own server or hosting. Company domains depend on Microsoft the most: 157 of 892 co.id domains (17.6%) point their MX at Exchange Online, and 199 (22.3%) authorise it to send in SPF. go.id barely does. 89.4% of go.id domains run their own or a shared mail server, and 67 use the shared `mail.go.id` service. In ac.id, Google receives mail for 57.4% of domains.

305 is a lower bound. 51 domains route inbound mail through a filtering gateway, and 19 of those also authorise Microsoft 365 in SPF, so their mailboxes are probably in Exchange Online too.

Full post: [Microsoft 365 Went Down Overnight. 17.6% of Indonesian co.id Domains Get Their Mail Through It](https://dev.to/kielltampubolon/microsoft-365-went-down-overnight-176-of-indonesian-coid-domains-get-their-mail-through-it-a59)

## Container trust stores: the eMudhra root in 30 Docker images

The last study moves from .id domains to containers. After the eMudhra key incident, Mozilla's NSS removed emSign ECC Root CA - G3 on 20 October, and Chrome scheduled its removal for 27 October. Browsers update themselves. Container images do not, and curl, Python, Go, Node and the JVM rely on the trust store in the image.

On 24 October I read the trust stores in 30 popular images straight from their registries. 10 still shipped G3, 10 had a bundle with G3 removed, and 10 had no CA bundle at all. By store type, G3 was in 8 of 20 system bundles, 4 of 5 Java `cacerts` files and 2 of 4 certifi copies.

Two results are relevant if you rely on a fresh pull to fix this. `python:3.12-slim` has a clean system bundle, but pip's vendored certifi still contains G3. `amazonlinux:2023` and `amazoncorretto:21` were built on 23 October, three days after the NSS fix, and still carried all four emSign roots.

Full post: [The eMudhra Fallout, Part 2: I Scanned 30 Docker Images. 10 Still Trust the Root Chrome Is Dropping](https://dev.to/kielltampubolon/the-emudhra-fallout-part-2-i-scanned-30-docker-images-10-still-trust-the-root-chrome-is-dropping-6lf)

## What a sysadmin in Indonesia can fix this week

All of these come from the posts above.

1. Lock down every domain that never sends mail. It takes a few minutes and needs no testing, because there is no legitimate mail to break:

```plaintext
example.go.id.         MX   0 .
example.go.id.         TXT  "v=spf1 -all"
_dmarc.example.go.id.  TXT  "v=DMARC1; p=reject; rua=mailto:dmarc-reports@example.go.id"
```

2. If your domain is at `p=none` and reports already arrive, read them. Fix every legitimate sender that fails SPF or DKIM alignment, then move to `p=quarantine`, then to `p=reject; sp=reject`. Keep SPF to one record with at most 10 lookups.
3. List every certificate you serve, who issued it and what renews it. If the answer is a person, that host goes on the automation list. On certbot, run `certbot renew --dry-run`, since staging already issues 64-day certificates. Search cron jobs and scripts for fixed renewal days such as 60, 80 or 83. Serve the full chain from `fullchain.pem`.
4. Add an outside expiry check that warns 14 days ahead:

```bash
echo | openssl s_client -connect example.go.id:443 -servername example.go.id 2>/dev/null \
  | openssl x509 -noout -enddate -checkend 1209600 || echo "expires within 14 days"
```

5. If your mail runs on Microsoft 365, check that your incident contact list exists somewhere other than Outlook. During an outage, leave MX records alone, since senders queue and retry, and tell people another way to reach you.
6. For each image you ship, find every trust store (system bundle, certifi, Java `cacerts`), grep each for `emSign ECC Root CA - G3`, and rebuild with `docker build --pull --no-cache`. Then check again, because a fresh build can still carry the old package.

More of my measurements are at [dev.to/kielltampubolon](https://dev.to/kielltampubolon).
