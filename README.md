# McKenzie Multibiz LLC — Company Website

Marketing website for **McKenzie Multibiz LLC**, a digital agency in Albuquerque, New Mexico.

🔗 **Live site:** https://mckenziemultibizllc.com

![McKenzie Multibiz website](screenshot.png)


## Built with
Next.js 16 · TypeScript · Tailwind CSS · Framer Motion · EmailJS · Vercel

## What I built
- A responsive single-page site: sticky navigation with a mobile menu, hero with stats, services, a four-step process, an about section and a contact form
- Scroll-triggered animations with Framer Motion, including a word-by-word headline reveal, fade-up sections and a scroll progress bar
- A contact form powered by EmailJS that delivers enquiries straight to the client's inbox, with the visitor's address set as reply-to
- All site copy kept in one file (`src/lib/site.ts`), so the client can update wording and services without touching layout code
- SEO setup: page metadata, auto-generated `sitemap.xml` and `robots.txt`, and a social share image
- Deployed on Vercel with a custom domain, HTTPS and environment variables for the EmailJS keys

## Documentation
I wrote a full step-by-step guide for the client covering local setup, EmailJS configuration, deployment, domain connection and troubleshooting: see [SETUP.md](SETUP.md).

## Run locally
```bash
npm install
npm run dev
```
