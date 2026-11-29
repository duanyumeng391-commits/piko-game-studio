# Piko Game Studio

Company website: https://pikogamestudio.com/

Static HTML and CSS, deployed from the root of `main` using GitHub Pages.

Contact: admin@pikogamestudio.com

## Preview

Run `python3 -m http.server 8080` in this directory and open http://localhost:8080.

Company address is intentionally omitted until independently verified.

## Domain configuration

DNS is hosted on Tencent Cloud DNSPod:

| Host | Type | Value |
| --- | --- | --- |
| `@` | A | `185.199.108.153` |
| `@` | A | `185.199.109.153` |
| `www` | CNAME | `duanyumeng391-commits.github.io` |

DNSPod's current plan permits two A records per hostname. Existing Zoho mail
records (MX, SPF, DKIM, DMARC and verification) are managed separately and must
be preserved when updating the website DNS.
