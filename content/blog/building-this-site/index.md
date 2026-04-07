+++
date = '2026-04-07'
draft = false
title = 'Building ffinlo.dev — Part 1: Domain, Holding Page, Hugo'
description = 'Registering a domain, shipping a CSS-only holding page, debugging Safari ch units, and scaffolding a Hugo site with Blowfish.'
tags = ['hugo', 'cloudflare', 'aws', 'terraform', 'infrastructure']
+++

This site exists because I wanted to learn AWS and Terraform properly — not from tutorials, but by deploying something real. The end goal is a Hugo static site on S3 + CloudFront, provisioned entirely with Terraform and deployed via GitHub Actions. This post covers the first leg: getting a domain, putting something live, and scaffolding the Hugo site that will eventually replace it.

## Domain and email

Registered `ffinlo.dev` through Cloudflare. Since Cloudflare already manages DNS, the custom domain setup was trivial — no nameserver migration, no propagation wait. Also set up `contact@ffinlo.dev` for a professional email endpoint.

## The holding page

Before building anything substantial, I wanted *something* live at the domain immediately. A single `index.html` deployed to Cloudflare Pages via Direct Upload — no repo, no build step, drag-and-drop a folder.

The page itself: dark background (`#0a0a0a`), monospace type, a CSS-only typewriter animation that types out "Nothing to see here..." then, after a beat, "Yet." on a new line. A subtitle fades in with the contact email. No JavaScript, no dependencies.

![The holding page typewriter animation](holding-page.gif)

### The two-line split was a mobile fix that improved the design

The original was a single-line animation. Problem: CSS typewriter relies on `width` animation with `overflow: hidden` and `white-space: nowrap` — fundamentally incompatible with text wrapping on small viewports. Splitting into two staggered lines fixed the responsive issue and accidentally improved the comedic timing. The pause before "Yet." appearing alone on its own line adds a beat.

### Safari renders `ch` units differently

This one was annoying. The typewriter animation uses `ch` units to size the text container, and `letter-spacing: 0.05em` on each character. Over 22 characters, that's `22 × 0.05em = 1.1em` of extra width that `Nch` doesn't account for — characters get clipped. Fix: `calc(22ch + 1.1em)`.

But Safari goes further. It computes `ch` units and `calc()` slightly differently from Chrome and Firefox. The period on "Yet." was consistently clipped in Safari only — rendering "Yet." as "Yet" with no visible period. The fix was crude but effective: allocate `5ch` for 4 characters and move on. A `box-sizing: border-box` interaction (the 2px cursor border eating into content width) compounded the problem.

Not glamorous debugging, but the kind of thing you only learn by shipping to real browsers.

## Scaffolding the Hugo site

With the holding page live, I moved to the real site. Chose Hugo because I know Go, it's a single binary, and it stays out of the way — the learning focus here is infrastructure, not frontend frameworks.

### Theme: Congo → Blowfish

Originally picked the Congo theme for its flexible homepage layouts and Tailwind CSS. Installed it via Hugo modules, copied the config files, ran `hugo server` — and hit a build error.

```
can't evaluate field Author in type *page.siteWrapper
```

Hugo v0.160.0 removed `.Site.Author`. Congo v2.13.0 still references it — ironically, inside a deprecation warning about that exact field. There's an approved 3-line fix ([PR #1150](https://github.com/jpanther/congo/pull/1150)) that's been sitting unmerged for weeks.

I could have patched it locally, but Congo's maintenance pace had slowed and I didn't want to carry overrides on a theme I'd just installed. Blowfish is a fork of Congo with the same config structure, more active maintenance, and Hugo 0.160 support out of the box. Switched before writing any content — low cost, better long-term bet. Full reasoning in [the decision record](https://github.com/ffwright/ffinlo.dev/blob/main/docs/decisions/001-congo-to-blowfish.md).

### Custom colour scheme and branding

Blowfish's default dark mode is a slate blue that looks like every other Blowfish site. Created a custom scheme (`ffinlo.css`) — near-black background matching the holding page's `#0a0a0a`, with teal (`#14b8a6`) as the primary accent. The "ff." mark (teal, bold, system sans-serif) serves as favicon, profile image, and header nav logo. One brand element, three uses.

### Homepage layout

Blowfish's built-in profile layout dumps all content into a single "Recent" list. Overrode it with a custom partial that keeps the profile header centred but makes the body left-aligned, with separate Projects and Blog sections divided by horizontal rules. Fought with Tailwind's `prose` class wanting to cap content width at `65ch` — ended up using an inline style override since the utility class wasn't winning the specificity battle against the theme's defaults.

## What's next

The site scaffolding is done. The todo list from here:

- **Terraform**: S3 bucket, CloudFront distribution, ACM certificate, Route53 DNS — all as code
- **GitHub Actions**: push to `main` triggers `hugo build` and syncs `public/` to S3
- **DNS cutover**: Cloudflare Pages holding page gets deleted, CNAME points to CloudFront
- **Content**: real project write-ups (anonymised where needed), more blog posts documenting the infrastructure build

The holding page was 15 minutes of work that taught me more about CSS cross-browser rendering than I expected. The Hugo scaffold was a couple of hours. The infrastructure that actually hosts this — that's where the real learning starts.
