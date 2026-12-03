# Pre-Launch Compliance Checklist (run on every salon, boutique or local business build)

Run before any site or preview goes to Drew for review. Report each item as pass, fixed, or flagged.

1. **Fonts:** Google Fonts or verified open-source only. No commercial or system-licensed font files unless the license is on record.
2. **Images:** list every image. Allowed: client-supplied (ownership confirmed), the business's own public photos used with permission, Pexels or Unsplash (credit line on the page), or Drew's own. Flag anything else for Drew to confirm or swap.
3. **Alt text:** meaningful images get a specific, accurate `alt`. Decorative images and icons get `alt=""` or `aria-hidden="true"`. A hero photo behind an H1 is decorative.
4. **Contrast (WCAG AA):** 4.5:1 for normal text, 3:1 for large text and UI parts. Check body, muted text, links, badges, placeholders, button text on its fill, and text on photos with overlays.
5. **Keyboard:** everything reachable by Tab, visible `:focus-visible` on light and dark sections, skip-to-content link, `<nav>`, `<main>`, real `<button>` and `<a href>`, no skipped heading levels (h1, h2, h3).
6. **Forms:** every input has a `<label for>`. Collect only what is needed (name, phone or email, what they want). No sensitive data. Say where the form goes (Netlify Forms or Formspree).
7. **Privacy page:** any site with a form gets a plain-English `privacy.html` linked in the footer. It must list real tools in use (forms host, fonts, maps, analytics). Template: the one on drewcoxwebdesign.com.
8. **Real details only:** name, address, phone, email, hours and services come from confirmed lead data. Never invent testimonials, review counts, awards, hours, addresses or years in business. Say what is missing.
9. **Testimonials:** only with the person's written OK on file. Otherwise cut them.
10. **Style bans:** zero em dashes and en dashes (write "to" for ranges), zero AI buzzwords, no clipart themes, no primary-color blocks.
11. **Repo hygiene:** no lead CSVs, send_log.csv, hot_leads.csv, logs/ or drafts/ tracked. `git status` reviewed. Nothing committed or pushed without Drew's yes.
