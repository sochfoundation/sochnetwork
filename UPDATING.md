# Updating the Soch Foundation Website

This guide covers every routine update. Always make changes on a new branch and open a Pull Request (PR) so a second pair of eyes can check the preview before merging to `main`.

---

## Ground Rules (Read First)

1. **File naming:** Use lowercase, hyphens, and no spaces. Avoid uploading raw camera or WhatsApp filenames for new assets.
   * Event photos: `assets/img/event-<short-slug>.webp` (or `.jpg`)
   * Team photos: `assets/img/team-<firstname>.jpg`
   * Legal aid PDFs: `assets/docs/legal-aid-pamphlet-<state>.pdf`
2. **Image compression:** Compress photos before uploading (target under **200 KB**). Event photos crop to `4:3` landscape; team photos crop to `3:4` portrait.
3. **Scroll animation:** Always keep `data-animate` on new `<article>` cards/events—`assets/js/main.js` uses it to fade elements in on scroll.
4. **Accessibility & speed:** Always add `alt` text on images and `loading="lazy"` on below-the-fold images.
5. **External links:** Always include `target="_blank" rel="noopener"`.

---

## 1. Add a New Conversation / Event

Adding an event touches **4 places across 2 files**.

### Step A — Upload the photo
Save a compressed landscape photo to `assets/img/event-<slug>.webp` (or `.jpg`).

### Step B — Update `conversations.html` (3 spots)
1. **Visible archive:** Paste a new `<article>` at the **top** of `<div class="event-list">`:
   ```html
   <article class="event" data-animate>
     <time datetime="YYYY-MM-DD">Month DD, YYYY</time>
     <div>
       <h3>Event Title</h3>
       <p>Two-sentence summary of the speaker(s) and topic.</p>
     </div>
     <img loading="lazy" src="assets/img/event-slug.webp" alt="Event Title">
   </article>
   ```
2. **Search metadata (`<head>`):** Add a matching `Event` JSON-LD block at the top of the existing Event scripts in `<head>`. (Use `OfflineEventAttendanceMode` for in-person or `OnlineEventAttendanceMode` for online.)
   ```html
   <script type="application/ld+json">{"@context":"https://schema.org","@type":"Event","name":"Event Title","startDate":"YYYY-MM-DD","eventAttendanceMode":"https://schema.org/OfflineEventAttendanceMode","eventStatus":"https://schema.org/EventScheduled","image":["https://sochnetwork.in/assets/img/event-slug.webp"],"description":"One-sentence summary.","organizer":{"@type":"Organization","name":"Soch Foundation","url":"https://sochnetwork.in/"}}</script>
   ```
3. **Speaker notice:** Scroll to `<div class="notice">` at the bottom of `conversations.html` and add the new speaker name(s).

### Step C — Update `index.html`
1. Under **Recent Conversations**, paste the same `<article class="event" data-animate>` at the top and **delete the 4th (oldest)** item so the homepage stays at 3 events.
2. *(Optional)* Under **Latest Updates**, swap in a short announcement if it's a major event, keeping the list to 3 items.

---

## 2. Publish a Blog Post (Card Index)

Essays are hosted externally (e.g., Substack) and indexed as cards on `blog.html`.

1. Open `blog.html` and find the **Posts** section (`<p class="section-label">Posts</p>`).
2. **First time only:** Change `<h2 class="section-title">Coming soon.</h2>` to `<h2 class="section-title">Published essays.</h2>`, remove `<p class="muted">Published essays will appear here...</p>`, and uncomment the `<div class="grid grid-3">` container.
3. Add a new card at the **top** of `<div class="grid grid-3">`:
   ```html
   <article class="card" data-animate>
     <p class="muted" style="font-size:.82rem;margin-bottom:.35rem;">Month YYYY · Author Name</p>
     <h3><a href="https://EXTERNAL-POST-URL" target="_blank" rel="noopener" style="color:inherit;text-decoration:none;">Essay Title →</a></h3>
     <p>One- or two-sentence teaser of the essay.</p>
   </article>
   ```

---

## 3. Add a News Item

1. Open `news.html` and locate `<div class="event-list">`.
2. **First time only:** Delete `<p class="muted">No news archived yet — check back soon.</p>`.
3. Paste a new entry at the **top** of `<div class="event-list">`:
   ```html
   <article class="event" data-animate>
     <time datetime="YYYY-MM-DD">Month DD, YYYY</time>
     <div>
       <h3>Headline</h3>
       <p>Short summary of the story. <a href="https://SOURCE-URL" target="_blank" rel="noopener" class="link-teal">Read source →</a></p>
     </div>
   </article>
   ```

---

## 4. Upload a New State Legal Aid Pamphlet

1. Save the PDF to `assets/docs/legal-aid-pamphlet-<state>.pdf`.
2. Open `legal-aid-resources.html` and add a new `<a class="resource">` inside `<div class="resource-list">`:
   ```html
   <a class="resource" href="assets/docs/legal-aid-pamphlet-state.pdf" target="_blank">
     <span><strong>State Name</strong><br><span class="muted">Free legal aid via [SLSA] &amp; NALSA (Language)</span></span>
     <span>↓ PDF</span>
   </a>
   ```

---

## 5. Add a Team Member or Advisor

* **Team (`about.html`):**
  1. Upload a portrait photo (`3:4` ratio) to `assets/img/team-<firstname>.jpg`.
  2. Add inside `<div class="team">`:
     ```html
     <article class="person" data-animate>
       <img loading="lazy" src="assets/img/team-name.jpg" alt="Full Name">
       <div>
         <h3>Full Name</h3>
         <p>One- or two-line bio.</p>
       </div>
     </article>
     ```
* **Advisors (`governance.html`):**
  1. Find `<h2 class="section-title">Advisors.</h2>`.
  2. Replace the placeholder `<p class="muted">...</p>` with the commented-out `<div class="grid grid-2">` containing `<article class="card" data-animate>` blocks (matching the Trustees section directly above it).

---

## 6. Activate Handbook Downloads (`handbook.html`)

When the Handbook PDF, Consultation Report, or Photo Gallery is ready:
1. Upload the PDF(s) to `assets/docs/`.
2. In `handbook.html`, replace the disabled `<span class="resource" style="opacity:.6;pointer-events:none;">...</span>` with a live link:
   ```html
   <a class="resource" href="assets/docs/handbook-for-sex-workers.pdf" target="_blank">
     <span><strong>Handbook (PDF)</strong><br><span class="muted">Full edition (English)</span></span>
     <span>↓ PDF</span>
   </a>
   ```
3. Once all three items are live, delete the `"This page is being finalised..."` paragraph below the list.

---

## 7. Reactivate Hidden Resource Categories (`resources.html`)

`resources.html` contains a commented-out `<div class="grid grid-3">` holding placeholders for **Publications**, **Reading Lists**, **Reports**, and **Toolkits**. To launch one:
1. Move that `<article class="card">` out of the HTML comment into the active `<div class="grid grid-3">` above it.
2. Wrap the `<h3>` title in an `<a href="your-page.html" style="color:inherit;text-decoration:none;">Title →</a>` and update the description.

---

## 8. Add a New Page or Change the Navigation

* **New page:** Duplicate an existing simple page (like `legal-aid-resources.html`), update `<title>`, `<meta name="description">`, `<link rel="canonical">`, `og:*`/`twitter:*` tags, `BreadcrumbList` JSON-LD, and add the new URL to `sitemap.xml` with today's `<lastmod>` date.
* **Header/Footer change:** The `<header>` and `<footer>` are duplicated in all 12 HTML files—any change to a top-level nav link must be applied to **every `.html` file**.

---

## 9. Enable Google Analytics (GA4)

`assets/js/main.js` already has a built-in GA4 loader that stays off while the ID is `G-XXXXXXXXXX`.
To turn analytics on, run a find-and-replace across all 12 `.html` files:
* Find: `data-ga4="G-XXXXXXXXXX"`
* Replace: `data-ga4="G-YOURREALID"`
