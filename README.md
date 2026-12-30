# RUKN (Igrant extract)

Static front-end copy extracted from the reference site for review and further development.

- Source URL: https://igrant.webflow.io/home-pages/home-v1
- Pages included: 10 main pages (home, about-us, services, visa, countries, contact-us, team, coaching, blog, career). Linked detail pages are not included by the owner's decision, so links to them return 404.
- Live: https://abizglobalservices.github.io/rukn/?v=1

## Legal note

The reference is a Webflow template (Igrant by Flowzai) which may be a paid template. Confirm a valid licence before any commercial or client use. Demo figures, fees, ratings and reviews in the template are placeholder content, not real proof. Branding and text replacement is a manual step for the owner.

## Run locally

Serve the folder under a /rukn/ sub-path, for example:

```bash
mkdir -p /tmp/serve && ln -sfn "$PWD" /tmp/serve/rukn
python3 -m http.server 8000 --directory /tmp/serve
# open http://localhost:8000/rukn/
```

Forms are visually identical but submission is disabled; connect a backend before use.
