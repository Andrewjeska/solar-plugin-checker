# Plug-in Solar Checker

A single-page tool that tells US residents whether plug-in (balcony) solar is legal where they live, and what to do next.

- Search by zip code or state, or click the tile map
- State law summary: wattage cap, effective date, renter/HOA rules, utility notice, certification
- Utility-specific steps (CA, NY, MD, CO, NJ so far), with zip-based utility suggestions
- Kit recommendations filtered by state cap, with a yearly savings estimate (EIA state prices)
- Renter notice-letter and landlord building-policy generators

It is one static file, `index.html`, with no build step. Data lives in the final `<script>` block.

## Affiliate links

Near the top of the script:

```js
const AFF={ez1:"",brightsaver:"",mango:"",ecoflow:"",craftstrom:""};
```

Paste a URL between the quotes. A "Check price" button appears only for kits with a link, links get `rel="sponsored"`, and an affiliate disclosure shows automatically once any link is set.

## Deploying

Any static host works. For Netlify: publish directory `.`, no build command.

## Data

Status as of December 7, 2026. Laws and utility rules change often; verify against state and utility sources before relying on them. Not legal advice.
