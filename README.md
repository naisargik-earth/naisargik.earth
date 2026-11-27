# naisargik.earth

Plain HTML and CSS. No build step.

```
index.html            → naisargik.earth/
services/index.html   → naisargik.earth/services/
about/index.html      → naisargik.earth/about/
style.css             → all colours and fonts (CSS variables at the top)
CNAME                 → tells GitHub Pages the custom domain
favicon.png           → add this yourself from the logo files
```

Notes links out to https://notes.naisargik.earth (Substack), so it has no file here.

## Preview locally

```
python3 -m http.server 8000
```

Then open http://localhost:8000.

## Deploy

The site is served by GitHub Pages from the `main` branch of
`naisargik-earth/naisargik.earth`. Pushing to `main` deploys it, usually within
a minute or two:

```
git add -A
git commit -m "Describe the change"
git push
```

Check progress under the repo's Actions tab.

## One-time setup (GitHub Pages + custom domain)

Only needed once. Kept here for reference if the domain or hosting ever changes.

1. Repo Settings → Pages → Source: deploy from branch `main`, folder `/ (root)`.
2. Check the site at https://naisargik-earth.github.io/naisargik.earth/.
3. In Settings → Pages → Custom domain, enter `www.naisargik.earth`.
4. At your DNS provider:
   - Screenshot the whole DNS table first.
   - Change the `www` CNAME from `ghs.googlehosted.com` to `naisargik-earth.github.io`.
   - For the bare `naisargik.earth`, add the A (and AAAA) records listed in
     GitHub's docs ("Managing a custom domain for your GitHub Pages site").
   - Do not touch MX, TXT, DKIM or DMARC records. They run your email.
5. Once the certificate is ready, tick "Enforce HTTPS".
6. In Google Sites, remove the custom domain and unpublish the old site.

If you'd rather drag and drop, Cloudflare Pages and Netlify both accept this
folder as is. You can delete the CNAME file in that case.

## Editing

- Copy changes: edit the HTML directly. Each page is self-contained.
- Colours and fonts: the variables at the top of `style.css`.
- Adding a page: copy `about/` to a new folder and add a link in each page's `<nav>`.
