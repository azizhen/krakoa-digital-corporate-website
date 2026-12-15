# Krakoa Digital website: handoff to Claude Code

Start Claude Code from this folder: `~/projects/platform-foundation/sites/krakoadigital`.

## Goal
Publish this static site on **Cloudflare Pages** (free) under the **azizhen** Cloudflare account, which is where Krakoa lives.
- Main domain: **krakoadigital.co.za** (plus www)
- **krakoadigital.com** and its www: permanent 301 redirect to https://krakoadigital.co.za
- Both domains are registered at **GoDaddy**. The registrations stay there, and DNS moves to Cloudflare.

## Credentials: strict rules
- For Krakoa, use **only the azizhen Doppler workplace**. The Doppler project is `krakoa`, and `~/projects/platform-foundation` is already scoped to `krakoa` / `prd`.
- First run `doppler me` and check that the workplace is **azizhen**. Stop if it isn't.
- Get the Cloudflare token from Doppler, for example `doppler secrets --only-names` to find its name. Then run commands through `doppler run -- …` so the token is never printed.
- **Never** use the Tessera Media Cloudflare account (tech-ops@tessera-media.com) or the Doppler setups from `ott-platform` / `tessera-infrastructure`.

## Steps
1. Check the Doppler workplace and the Cloudflare token: `GET /user/tokens/verify` and `GET /accounts`. The account should be azizhen's.
2. Replace `CONTACT_EMAIL` in `index.html` with the real contact address. Ask Aziz which one.
3. Add the zones `krakoadigital.co.za` and `krakoadigital.com` (Free plan). Note the nameservers Cloudflare assigns.
4. At GoDaddy, change both domains to the Cloudflare nameservers. Confirm with Aziz before saving, since this is an account setting.
5. Create the Pages project `krakoadigital` and deploy this folder: `doppler run -- npx wrangler pages deploy . --project-name krakoadigital`. Leave `HANDOFF.md` out of the upload.
6. Attach the custom domains `krakoadigital.co.za` and `www.krakoadigital.co.za` to the Pages project.
7. On the `.com` zone, add a redirect rule: every request goes to `https://krakoadigital.co.za${path}` with a 301. Add proxied placeholder DNS records so the rule fires.
8. Turn on Always Use HTTPS. Then check that all four hostnames load or redirect correctly.

## Site
- Plain static HTML: `index.html`, `favicon.svg`, `robots.txt`, `sitemap.xml`. There is no build step.
- Positioning: agentic, AI-driven software development and accelerated delivery.
- No clients are named. Get permission before adding Tessera Media or anyone else.
- No email on the domains yet. Cloudflare Email Routing is a free option later.
