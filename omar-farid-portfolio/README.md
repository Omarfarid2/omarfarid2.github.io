# Omar Mohammed Farid — Portfolio

A static website: plain HTML, CSS and JavaScript. No build step, nothing to install.

## Files

| File | What it is |
|---|---|
| `index.html` | The whole website: all text, styles and scripts |
| `omar-card.jpg`, `omar-card-sm.jpg` | Portrait (large and mobile sizes) |
| `og.jpg` | Preview image shown when the link is shared on LinkedIn or WhatsApp |
| `Omar-Mohammed-Farid-CV.pdf` | The file the "Download my CV" button serves |
| `netlify.toml` | Hosting settings for Netlify (caching and security headers) |

## Deploy on GitHub Pages (free) — recommended for Egypt

Since June 2026, Egyptian internet providers have been blocking `*.netlify.app` sites, so recruiters in Egypt can't open a Netlify site without a VPN. GitHub Pages (`*.github.io`) loads normally.

1. Sign up at https://github.com/signup. Your username becomes your address, so pick something professional, e.g. `omarfarid`.
2. Click **+ → New repository**. Name it exactly `USERNAME.github.io` (with your real username, e.g. `omarfarid.github.io`). Set it to **Public**, then click **Create repository**.
3. On the new repository page click **uploading an existing file**. Unzip this package and drag in everything **inside** the folder (`index.html`, the `.jpg` files, the `.pdf`). Don't drag the folder itself. Click **Commit changes**.
4. Go to **Settings → Pages**. Under "Build and deployment", set Source to **Deploy from a branch**, Branch to **main** and folder to **/ (root)**, then click **Save**.
5. Wait 1–2 minutes and open `https://USERNAME.github.io`. The page at Settings → Pages shows the live link once it's ready.

**To update later:** open the repository, click **Add file → Upload files**, drag in the changed files (same names) and click **Commit changes**. The site updates within about a minute.

After the first deploy, change `og.jpg` in the two `og:image` / `twitter:image` lines of `index.html` to the full address, e.g. `https://omarfarid.github.io/og.jpg`, as described below.

## Deploy on Netlify (free, but blocked in Egypt as of 2026)

1. Go to https://app.netlify.com/signup and sign up (GitHub, Google or email).
2. In the dashboard choose **Add new project → Deploy manually**.
3. Unzip this package, then drag the **folder** (the one containing `index.html`) onto the upload area.
4. Wait about 30 seconds. Netlify shows a URL like `https://random-name-123.netlify.app`.
5. Rename it: **Project configuration → General → Project details → Change project name**, for example `omar-farid`. Your URL becomes `https://omar-farid.netlify.app`.
6. Open that URL on your phone with Wi-Fi off (mobile data) to confirm it works from anywhere.

### After the first deploy: make the share preview image absolute

LinkedIn and WhatsApp need a full URL for the preview image. In `index.html`, change these two lines:

```html
<meta property="og:image" content="og.jpg">
<meta name="twitter:image" content="og.jpg">
```

to (using your real address):

```html
<meta property="og:image" content="https://omar-farid.netlify.app/og.jpg">
<meta name="twitter:image" content="https://omar-farid.netlify.app/og.jpg">
```

Also add `<meta property="og:url" content="https://omar-farid.netlify.app/">` beside them, then redeploy (below).
Check the preview at https://www.linkedin.com/post-inspector/ .

## Update the site later

1. Edit `index.html` in any text editor (VS Code is free). Every section is marked with a comment such as `<!-- EXPERIENCE -->`.
2. In Netlify open your project → **Deploys** → drag the updated folder onto the "Drag and drop" area.
3. The live site updates in under a minute; the URL stays the same.

Common edits:
- **New job or internship:** copy one `<li class="job reveal">…</li>` block in the Experience section and change the text.
- **New project:** copy one `<article class="proj reveal">…</article>` block. Keep the label honest: `Academic project`, `Internship work`, `Personal project` or `Competition`. To use a real photo, replace the `<svg>…</svg>` inside `<div class="art">` with `<img src="my-photo.jpg" alt="Description" style="width:100%;height:100%;object-fit:cover">` and put the image in the folder.
- **New CV:** export a PDF from Word and save it over `Omar-Mohammed-Farid-CV.pdf` with the same name.
- **New photo:** replace `omar-card.jpg` (about 1100 px wide) and `omar-card-sm.jpg` (about 640 px wide).

## Custom domain (optional, paid)

1. Buy a domain such as `omarfarid.com` (roughly USD 10–15 a year) from Namecheap, Cloudflare or Porkbun.
2. In Netlify: **Domain management → Add a domain** and follow the DNS steps it shows.
3. Netlify issues the HTTPS certificate automatically. Update the `og:image` / `og:url` addresses to the new domain.
