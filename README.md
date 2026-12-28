# Soleil Solutions website

A single-page website in English, French and Spanish (Venezuela) for Soleil Solutions, a creative production and design business in Vancouver, British Columbia, led by Daniel Alvarez.

Visitors can't buy anything on the site. Its purpose is to explain the work and invite people to get in touch.

## Page contents
- Header with logo, navigation and three language buttons
- Opening screen with a sun and an animated network that reacts to the pointer
- Introduction
- Services: creative production and design, 3D-printed parts, food production systems
- How we work together
- About Daniel
- Contact: email link, form and a short privacy notice

## Files
| File | Purpose |
|---|---|
| `index.html` | The whole site: HTML, CSS and JavaScript |
| `logo.png` | Daniel's logo (you add this). The site hides the image if the file is missing |
| `README.md` | This document |

There is no build step and nothing to install. Fonts (Fraunces and Figtree) load from Google Fonts, with system fallbacks.

## Preview locally
Open `index.html` in a browser. The contact form only works once the site is on Netlify.

## Editing

### Text and languages
- English is the text inside each element. French is in `data-fr` and Spanish is in `data-es`.
- Update all three together.
- An element with `data-fr` must also have `data-es`, and should contain text only, because switching languages replaces its contents.
- In HTML attributes, write `&` as `&amp;` and `"` as `&quot;`.
- The page title and search description stay in English when the language changes.
- The page opens in English and doesn't remember the visitor's language choice.
- Spanish addresses the visitor as *usted*.

### Colours
Edit the variables under `:root`.

| Variable | Value | Use |
|---|---|---|
| `--sun` | `#E9AB17` | Main colour: opening screen, process and contact sections |
| `--plum` | `#3D1936` | Text, buttons, footer |
| `--flare` | `#FF4D00` | The sun shape |
| `--paper` | `#FFF8E6` | Light background |

The animation colours are set separately in the script (`#3D1936` and `#FF4D00`), so change them there too. Avoid small orange text on yellow, which is hard to read.

### Logo
Name the file `logo.png`, exactly and in lower case. A transparent background works best. It displays 3rem high.

The logo is marked as decorative because the business name appears beside it.

### Email address
The temporary address is `dnl187@gmail.com`. To change it:
1. In `index.html`, replace both the link target and the visible text.
2. In Netlify, update the form notification recipient.
3. Send a test message.

### Animation
In the script, `90` caps the number of points and `130` sets how far apart they can connect. The animation holds still for visitors who prefer reduced motion.

## Deployment
1. Create a GitHub repository for this site, separate from any other.
2. Upload `index.html`, `logo.png` and `README.md` to the repository root.
3. In Netlify, import the repository as a new site.
4. Leave the build command empty and set the publish directory to the repository root.

Netlify then publishes each commit to the production branch.

## Contact form
1. In Netlify, open Forms and enable form detection.
2. Redeploy the site.
3. Add an email notification for the `contact` form.
4. Send a test message and check the spam folder.

## Domain
No domain yet. `soleilsolutions.ca` is the likely choice, if available.

- Have Daniel register it in his own name, so he keeps control of it.
- Add it in Netlify under Domain management and use the DNS records shown there.
- Turn on auto-renew and two-factor authentication.
- If email is later set up on the domain, keep its MX, SPF, DKIM and DMARC records when changing website records.

## Ownership and access
Agree these in writing before launch:
- Who owns the domain, repository, Netlify site and content
- Who pays for renewals and hosting
- Who makes updates, and how quickly
- How the site is handed over if the arrangement ends

## Privacy
The form collects a name, email address and message. Keep submissions only as long as needed, limit who can see them, and delete them on request.

The notice on the page is a basic one and isn't legal advice. Review it against British Columbia's Personal Information Protection Act and any rules that apply to clients abroad, especially in Spain.

## Checks before publishing
- [ ] Daniel has approved all content
- [ ] French and Spanish have been proofread
- [ ] All three language buttons work
- [ ] Logo appears and Daniel has the right to use it
- [ ] Layout works on a phone and a computer
- [ ] Email link and contact form work
- [ ] HTTPS works on the domain
- [ ] Every service listed is one Soleil Solutions can deliver

## Still to do
- [ ] Add the logo
- [ ] Choose and register a domain
- [ ] Replace the temporary email address
- [ ] Add a photo, if wanted (the page has no photo section yet)
- [ ] Review the privacy notice

## Notes
- Don't commit passwords, access tokens or client information to the repository.
- To undo a bad update, publish an earlier deploy from Netlify's Deploys page, then fix the file in GitHub.
