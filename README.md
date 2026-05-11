# Puppy Bird Enterprises

Source for [puppybirdenterprises.com](https://puppybirdenterprises.com). Independent iOS studio.

## Structure

```
site/                      production source
  index.html               home
  blog/index.html          blog index
  blog/<slug>/index.html   essays
  privacy/index.html       privacy page
  styles.css               shared styles
  favicon.svg              favicon
  vercel.json              hosting config (clean URLs, security headers)
  robots.txt
  sitemap.xml

drafts/                    essay markdown sources
mockups/                   design iterations
research/                  weekly research log
decisions_log/             decision history
```

## Local preview

Any static server works. Example with Python:

```
cd site
python -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

Hosted on Vercel, connected to this GitHub repo. Domain `puppybirdenterprises.com` points at Vercel via apex `A` record and `www` `CNAME` configured in GoDaddy.

To deploy a change:

```
git add .
git commit -m "describe the change"
git push
```

Vercel auto-deploys from `main`.

## Contact

`jon@puppybirdenterprises.com`
