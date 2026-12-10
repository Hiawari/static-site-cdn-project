# Static Site + CDN Deployment Project

## What is included
- `index.html` — responsive student portfolio page
- `styles.v1.css` — responsive styling
- `script.v1.js` — small JavaScript enhancement
- `_headers` — deliberate cache headers for Netlify
- This README — deployment and submission instructions

## Before publishing
1. Open `index.html` and replace **Your Name** with your name.
2. Replace `yourname@example.com` with an email address you want to publish, or remove the email button.
3. Update the skills and project descriptions so they accurately describe your own work.
4. Save the files. Keep `_headers` in the same folder as `index.html`.

## Deploy free with Netlify
1. Create/sign in to a Netlify account: https://app.netlify.com/
2. Unzip this project on your computer.
3. In Netlify, choose **Add new site** / **Deploy manually** (the wording may vary).
4. Drag the unzipped project folder (the folder containing `index.html` and `_headers`) into the deploy area.
5. Wait for the deployment to finish. Netlify provides a public `https://...netlify.app` URL.
6. Open that URL in a private/incognito window to confirm that it works without signing in.
7. Optional: connect a domain you own from the site's **Domain management** settings. Netlify can provide HTTPS for the configured domain.

## Cache strategy
- HTML (`/` and `/*.html`): `Cache-Control: public, max-age=0, must-revalidate`. Browsers/CDNs should revalidate HTML so visitors can discover the latest page version.
- CSS and JavaScript: `Cache-Control: public, max-age=31536000, immutable`. These assets use versioned filenames (`styles.v1.css` and `script.v1.js`), so they can be cached for one year. If you change an asset, rename it to `styles.v2.css` or `script.v2.js` and update the HTML reference.
- HTTPS: Netlify provisions HTTPS for the generated `netlify.app` subdomain.

## How to verify
1. Visit the public URL in a private/incognito window.
2. Check that the page loads and navigation works on desktop and mobile.
3. In browser Developer Tools → Network, reload the page and inspect the `index.html`, CSS and JS responses. Confirm the `Cache-Control` response headers match the policy above.
4. Confirm the address begins with `https://`.

## Submission
- Deploy the site and copy the public HTTPS URL.
- Upload this ZIP to Google Drive.
- Set General access to **Anyone with the link** (Viewer).
- Submit the Google Drive share link along with the live HTTPS URL and a short cache-strategy note.

### Suggested cache-strategy note
"HTML is served with `max-age=0, must-revalidate` so browsers revalidate the page and receive updates. Versioned CSS and JavaScript files are served with `max-age=31536000, immutable` for efficient caching. The site is deployed on Netlify with HTTPS."
