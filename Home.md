# GatsbyJS Checklist

## Google Analytics set up, added in

`npm install --save gatsby-plugin-google-analytics`

[https://www.gatsbyjs.org/packages/gatsby-plugin-google-analytics/](https://www.gatsbyjs.org/packages/gatsby-plugin-google-analytics/)

## Redirects added

Create _static_ folder, create __redirects_

```
/classes.html              	/classes
/team.html					/about
/membership.html			/prices
/contact.html				/contact-find-us
/facilities.html			/mixed-gym
```

## curl [url]
See rendered HTML that Google will crawl, check for anomalies

## Create environment variables, ready for production deployment

Create env vars in Netlify if necessary

## Check for purged CSS that shouldn't be purged

Fix if necessary

## Check your basic SEO

All title tags, description tags, ALT tags for images done?

## Lighthouse Audit

Should be getting at least greens ideally!

## Configure Netlify to handle A & WWW changes

[https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/#configure-an-apex-domain](https://docs.netlify.com/domains-https/custom-domains/configure-external-dns/#configure-an-apex-domain)