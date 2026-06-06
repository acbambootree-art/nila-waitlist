# NILA — Waitlist

A single-page waitlist / pre-order capture for **NILA**, a sea-aged wine.

Pure static HTML + CSS + a tiny inline JS. No build step.

## Deploy

### Vercel (recommended)
1. Sign in at [vercel.com](https://vercel.com)
2. **Add New Project → Import** this repo
3. Framework Preset: **Other** (Vercel auto-detects the static site)
4. Click **Deploy** — that's it.

### Netlify
1. **Add new site → Import an existing project**, pick this repo
2. Leave build command empty, publish directory `.`
3. Deploy

### GitHub Pages
1. Repo **Settings → Pages** → Source: `main` branch / root
2. Site goes live at `https://<user>.github.io/<repo>/`

## Wire up the form

The form ships in **demo mode** — it shows the success state but doesn't actually send anything. To capture real emails:

Open `index.html` and replace:

```js
const FORM_ENDPOINT = "REPLACE_ME";
```

with your real endpoint, for example:

- **Formspree** — `https://formspree.io/f/yourFormId`
- **ConvertKit** — your form's API endpoint
- **Mailchimp** — Mailchimp embedded form endpoint
- **Beehiiv** — your publication's signup endpoint
- **Buttondown** — `https://buttondown.email/api/emails/embed-subscribe/<username>`

The POST body sends `{ email, source: "waitlist-landing" }` as JSON. Most form providers accept that shape; if yours needs `application/x-www-form-urlencoded` instead, tweak the `fetch` in the inline `<script>`.

## Hero media

There's a clearly-commented `<!-- HERO MEDIA SLOT -->` in the hero where a background video or image can be dropped in (example snippet included in the comment). Until then, a pure-CSS shimmer fills it.

## Editing copy

All copy lives in `index.html` — hero tagline, story narrative, scarcity line, form headline, success message. Hand-edit and re-deploy.
