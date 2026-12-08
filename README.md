# Systematic Reasoning Website

The public site for Systematic Reasoning Inc. and ForgeIQX, served at systematicreasoning.com.

## Structure

```
├── index.html             # ForgeIQX product page
├── assets/site.css        # Styles for the product page
├── architecture/index.html  # Architecture paper (self-contained)
├── 404.html               # Not-found page
├── CNAME                  # Custom domain
├── robots.txt
└── sitemap.xml
```

There is no build step. The pages are plain HTML and CSS.

## Editing the product page

- Product screens are drawn in HTML. Their data is fictional ("Example Trust") and each one is labeled illustrative. Keep customer names, usernames and real findings out of them.
- Bars and meters take their value from a `--v` custom property on the element, for example `style="--v:67%"`. That is the only inline style in the page.
- `assets/site.css` is grouped by page section in the order the sections appear.
- Links to the old single-page site (`#/architecture`) redirect to `/architecture/`.

## Deployment

GitHub Pages deploys `main` automatically. DNS is on Cloudflare: `www` is a CNAME to `systematicreasoning.github.io`, and the apex has A records for 185.199.108.153 through 185.199.111.153.
