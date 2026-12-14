# Soch Foundation Website (`sochnetwork.in`)

Static HTML, CSS, and vanilla JavaScript site for **Soch Foundation**. There is no build step, package manager, or framework—editing an HTML file and pushing to `main` updates the live site directly.

**For step-by-step instructions on adding events, blog cards, news, pamphlets, or team members, read [`UPDATING.md`](UPDATING.md).**

---

## Repository Structure

```text
├── index.html                  # Homepage (Hero, What We Do, top 3 Conversations, top 3 Updates)
├── about.html                  # Story & Team grid
├── conversations.html          # Full archive of lectures, panels & workshops + Event JSON-LD
├── projects.html               # Current work overview
├── handbook.html               # Handbook for Sex Workers (rights, glossary, contacts, downloads)
├── resources.html              # Resource library hub (has hidden future cards in HTML comments)
├── legal-aid-resources.html    # State-wise legal aid PDFs
├── blog.html                   # Submission guidelines + Index of published essay cards
├── news.html                   # Running news archive
├── governance.html             # Trustees, Advisors, 12AB/80G/DARPAN FAQs
├── contact.html                # Contact details + Formspree form
├── 404.html                    # Custom not-found page
├── sitemap.xml                 # Manual SEO sitemap (update whenever a new page is added)
├── robots.txt                  # Search engine rules
├── site.webmanifest            # PWA / favicon manifest
├── UPDATING.md                 # Team playbook for routine website updates
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md # Pre-merge checklist for GitHub PRs
└── assets/
    ├── css/styles.css          # All site styles
    ├── js/main.js              # Mobile nav toggle, scroll animations ([data-animate]), GA4 loader
    ├── img/                    # Logos, event photos, team headshots
    ├── docs/                   # Downloadable PDFs (state pamphlets, reports)
    └── favicons/               # Browser and mobile icons
```

---

## Accounts & Operational Ownership

> **Do not commit passwords or API keys here.** Only record *who* holds access so handoffs don't break when team members graduate or rotate out.

| Service | Details / Reference | Current Owner | Backup Owner |
| :--- | :--- | :--- | :--- |
| **Domain (`sochnetwork.in`)** | Registrar & DNS | *[Add Name]* | *[Add Name]* |
| **GitHub Repo & Hosting** | Deployment & branch permissions | *[Add Name]* | *[Add Name]* |
| **Contact Form (Formspree)** | Endpoint `https://formspree.io/f/xqejepbk` (`contact.html`) | *[Add Name]* | *[Add Name]* |
| **Email (`hello@sochnetwork.in`)** | Primary inbox & blog submissions | *[Add Name]* | *[Add Name]* |
| **Google Analytics (GA4)** | Currently dormant (`G-XXXXXXXXXX` in `<html>` tags) | *[Add Name]* | *[Add Name]* |
| **Instagram & LinkedIn** | `@soch__foundation` / `sochfoundationindia` | *[Add Name]* | *[Add Name]* |

---

## Local Preview

Because the site is pure static HTML, you can preview changes without installing anything:

* Double-click any `.html` file to open it in your browser, **or**
* Run `python3 -m http.server 8000` in the repo root and visit `http://localhost:8000`.
