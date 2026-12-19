# dharalanddev.com

Static site for Dhara Land & Development LLP. Plain HTML/CSS/JS — no build step.
Push to `main` → GitHub Actions mirrors the repo to MilesWeb `public_html` over SFTP
(`.github/workflows/deploy.yml`). `.htaccess`, `.well-known/` and `cgi-bin/` on the
server are never touched.

## Pages
index · dhara-model · upcoming-projects (waitlist form) · land-to-home (turnkey homes, ~₹2–5 Cr clients) ·
land-advisory (large holdings, 30–100+ ac) · why-nilgiris · about · partner (landowners / financing /
professionals) · faq (FAQPage schema) · contact (enquiry form) · privacy · thank-you · 404

Header and footer are repeated in every page — change all pages together.

## Before launch
1. **Zoho forms** - DONE 26 Sep 2026. One Leads webform "Dhara Website" in Dhara's CRM
   (org 60073533465); both site forms post to it (IDs in upcoming-projects.html / contact.html).
   Fields: Company (hidden, "Website enquiry" - mandatory in Zoho), First/Last Name, Email, Phone,
   Description. Country / location / size / budget / purpose / timeline / message and the
   originating form ("Submitted from: Waitlist|Contact") are folded into Description by
   assets/js/site.js. Redirect: https://dharalanddev.com/thank-you.html.
   Automation: workflow rule "Website lead alert" emails info@ (Company = "Website enquiry");
   webform acknowledgement sends template "Website enquiry acknowledgement" to the enquirer.
   NOTE: editing the webform in Zoho regenerates xnQsjsdp/xmIwtLD - re-copy them here.
2. **Photos** — DONE 19 Dec 2026. Unsplash-licence photos (free commercial use, no credit required).
   Per-page hero via `.hero-photo.ph-*` classes in site.css (1920px + 960px mobile versions):
   - Home `ph-home` → hero-coonoor-tea-mist = Gaurav Gupta, Coonoor (unsplash.com/photos/dEEDhAWH95o)
   - Land-to-Home `ph-l2h` → hero-ooty-tea-cottage (mirrored) = vijay s, Ooty (unsplash.com/photos/3bylsi_8Nrw)
   - Land Advisory `ph-advisory` → hero-ooty-mountain-estate = Vishal Anand, Ooty (unsplash.com/photos/zW1-GugclxQ)
   - Why the Nilgiris `ph-why` → hero-ooty-tea-lake (top cropped) = mugi jo, Ooty (unsplash.com/photos/6qUltw7SjzM)
   - Upcoming Projects `ph-upcoming` → hero-coonoor-tea-slopes = Vinod Parambeth, Coonoor (unsplash.com/photos/FgT8P_XINfE)
   - Home + About photo slots → coonoor-tea-slopes.jpg (same Vinod Parambeth photo)
   The Dhara Model, About, thank-you, 404 keep the plain green banner (no ph-* class).
   Contact, FAQ, Partner, Privacy use the short light `.page-head` header (no banner).
   Replace the About photo with a real photo of Ravi & Chanakya on site when available.
3. **404 page** — `.htaccess` is not deployed (server-managed). Add `ErrorDocument 404 /404.html` to it once via mPanel File Manager.
4. **WhatsApp** — intentionally hidden until the number is decided.

## Wording guardrails
- Never say a Dhara project *is* DTCP-approved until the sanction is in hand.
- No survey/patta numbers, exact villages or prices on the public site.
- No return/appreciation promises. No bookings, pricing or allotment language
  before TNRERA registration.
