# Systematic Reasoning Website

Corporate website for Systematic Reasoning Inc.

## Setup

Static site hosted on GitHub Pages behind Cloudflare.

## Structure

```
├── index.html      # Main landing page
├── CNAME           # Custom domain (systematicreasoning.com)
├── robots.txt      # Search engine directives
├── sitemap.xml     # Sitemap
└── README.md       # This file
```

## Deployment

Automatically deployed via GitHub Pages when changes are pushed to `main`.

## DNS (Cloudflare)

Point to GitHub Pages:
- CNAME: `www` → `systematicreasoning.github.io`
- A records for apex domain:
  - `185.199.108.153`
  - `185.199.109.153`
  - `185.199.110.153`
  - `185.199.111.153`

---

© 2025 Systematic Reasoning Inc.
