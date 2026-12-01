# VoxPopulAI

**Voice of the People in the AI Age**

An independent, reader-supported publication explaining what the AI news deluge means for everyday people — and how to advocate for yourself in representation, policy, and at work.

## Site structure

```
voxpopulai/
├── index.html           Homepage
├── brief.html           The Brief — daily digest
├── ai-hiring-screening.html  Article: AI hiring and your rights (3-tier reading model; /article redirects here)
├── policy-watch.html    Policy Watch — sourced tracker, federal → state → local → global
├── take-action.html     Take Action — scripts, templates, story form
├── faq.html             AI Policy FAQ (FAQPage schema)
├── student-ai-guide.html  Student AI guide
├── about.html, editorial-policy.html, how-we-source.html, corrections.html, contact.html  Trust pages
├── thanks.html, 404.html  Form success page and not-found page
├── robots.txt, sitemap.xml, llms.txt  Crawler and AI-assistant files
├── assets/
│   ├── css/styles.css   Shared styles + responsive breakpoints
│   └── js/main.js       Shared JS (nav, donate modal, cookie handling)
├── netlify.toml         Netlify deployment config
└── README.md
```

## Tech stack

Pure HTML, CSS, and vanilla JavaScript — no build step, no framework, no dependencies. Deployable anywhere static files are served.

- Fonts: [Inter](https://fonts.google.com/specimen/Inter) + [Lora](https://fonts.google.com/specimen/Lora) via Google Fonts
- Deployment: Netlify
- Analytics: to be configured
- Forms: Netlify Forms (newsletter, contact, story). Enable form detection in Netlify: Site configuration → Forms.
- Newsletter delivery: to be integrated (export from Netlify Forms, or connect Mailchimp / ConvertKit)
- Payments: not live. The donate modal says giving is not open yet; wire Stripe before changing it.

## AEO / SEO conventions

- Every page has a canonical URL, Open Graph tags and JSON-LD (NewsMediaOrganization + page type).
- Lead each page or entry with a short direct answer; use question-shaped headings where natural.
- Every factual claim links to a source; bill statuses carry a "checked" date.
- Add new pages to sitemap.xml and llms.txt, and log fixes on corrections.html.

## Running locally

Open any HTML file directly in a browser, or use a local server:

```bash
npx serve .
# or
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploying to Netlify

1. Push this folder to a GitHub repo at `github.com/rishidiwan/voxpopulai`
2. Log in to [netlify.com](https://netlify.com)
3. Click **Add new site → Import an existing project**
4. Connect GitHub and select the `voxpopulai` repo
5. Build settings: leave blank (static site, no build command)
6. Click **Deploy site**

Netlify will assign a `*.netlify.app` subdomain. To use `voxpopulai.org`, add the domain under **Site configuration → Domain management**.

## Content pillars

| Pillar | Description |
|--------|-------------|
| Understand | AI news in plain language |
| Your Impact | How AI affects your work, data, and rights |
| Take Action | Advocacy tools and templates |
| Policy Watch | Global → federal → state → local legislation |
| Community | Verified reader stories |

## Credibility framework

- Source transparency on every article
- Editorial board of diverse voices (labor, policy, civil rights, tech)
- Public corrections log
- Community-verified badge for reader submissions
- No AI corporate funding — supported by readers and foundations

## License

Content © VoxPopulAI. Code available under MIT License.
