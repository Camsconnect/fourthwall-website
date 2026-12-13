# Fourthwall Trading website

Website for **Fourthwall Trading LTD**, the UK supplier of the **Deyvon** range of personal care, protection and hygiene products. The site is for appointed distributors across the United Kingdom and Africa.

Built by Camsnett.

## What's here

```
index.html      The whole site: one page with its own styles and scripts
img/            The 14 photos used on the site
```

There is no build step. The site is plain HTML, so any static host can serve it as it is.

## Sections

Overview · About Us · Products · How We Work · Shipping Policy · News · Contact (with the distributor application form)

## Before going live

- Add the full phone number. It shows as "to confirm".
- Confirm the email address. The site uses info@fourthwalltradingltd.co.uk, but the domain is fourthwalltrading.co.uk.
- Swap in the Deyvon and Fourthwall logos when they are approved.
- Connect the distributor application form to the sales inbox. Until then it only shows a preview message.
- The Distributor Login button shows "(soon)" until the Phase 2 portal is built.

## Deploying

**Netlify:** drag this folder onto app.netlify.com/drop, or connect this repository. Leave the build command empty and set the publish directory to the repository root.

**Hostinger:** upload `index.html` and the `img` folder to `public_html`.

**GitHub Pages:** go to Settings, then Pages, then deploy from branch `main` at `/ (root)`.

To use the domain fourthwalltrading.co.uk, add the DNS records your host gives you at the domain registrar. If the business email runs through Hostinger, change only the A and CNAME records, not the nameservers.

## Fonts

Outfit, IBM Plex Sans and IBM Plex Mono load from Google Fonts.
