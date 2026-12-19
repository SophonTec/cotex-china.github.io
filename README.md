# CoTeX China Website

Official English-language B2B website for YIWU COTEX IMPORT & EXPORT CO., LTD.

Live site: https://www.cotex-china.com/

## Current release

**v0.4.4 — Contact Location Update** updates the shared Contact Us/footer on all six content pages. It changes the two map links, adds the supplied location QR code and removes the visible release label. All other page content and the approved collection sizing remain unchanged. Previous release tags, including `v0.4.3`, `4-category` and `Pakistan`, remain unchanged.

## Contact Us and QR provenance

The shared Contact Us section uses `https://j.map.baidu.com/59/2IFM` for both the street-address and “View Location on Baidu Maps” links. It includes the supplied location QR image below the Yiwu office details and the exact requested caption, `Scan Here for Loacation`. The visible `4-category · v0.4.3` footer label is removed; copyright remains. Version numbers are retained only in internal metadata and asset cache keys, not displayed in the footer.

`assets/images/site/address-qrcode.png` is a byte-identical copy of `~/Downloads/address_qrcode.png` (86×86px). It is displayed at 129×129px with 12px white padding on each side (153×153px total), using pixelated scaling to keep its modules crisp. The QR payload is `https://j.map.baidu.com/t/gmIowv`; on 2026-10-12, both this mobile link and the new address link resolved to Baidu POI `42a4bf3e41dcd4da6f4760f4`. The mobile QR link may open Baidu's app handoff/download page. Address wording, GPS coordinates, phone, email and link underlines remain unchanged.

## Retained Homepage V2 design

The **v0.4.3 Collections Composition Fix** remains in place: desktop sections follow the approved images' near-16:9 proportions; mobile keeps the stacked layout with individually positioned product images. The v0.4.4 contact update does not change collection sizing, copy, typography, CTAs or artwork.

The underlying Homepage V2 design implements `CoTeX网站-V2修改.docx`:

- Three distinct editorial hero compositions: left-aligned silk story, right-aligned creative story, and a centered mother/daughter story. Each has a different CTA treatment and subtle animation.
- New COTEX AT A GLANCE overview with four capabilities, supplied fabric artwork, thin dividers and a link to About Us.
- Four full-bleed, gap-free, alternating collections using the corrected approved images, Bodoni Moda and DM Sans. Their English copy remains unchanged. Proportional desktop heights preserve over 99% of the source composition at 1280px, 1440px and 1920px instead of cropping it into shallow strips; text stays within a centered safe area up to 1280px.
- The complete About Us implementation is reused on HOME in its existing order, without redesign or summarization. The compact former homepage company/global sections are removed.
- Header, standalone About Us/product main content and all 127 products retain their approved content and presentation. Generated subpages incorporate only the shared contact/footer updates and release metadata/cache keys.
- Original address wording, GPS coordinates, telephone and email are preserved. The new map URL and supplied QR code are shared consistently across all six content pages.
- Responsive layout, reduced-motion support, image lightbox, lazy loading and versioned assets.

This is a trade-oriented presentation site, without retail pricing, shopping cart, checkout or payment features. The 2005 history describes the family business origins, not a claim about the legal incorporation date of COTEX.

## Static deployment and local editing

The deployed site is plain HTML, CSS and JavaScript. GitHub Pages serves the repository root on `main`; there is **no server-side runtime, npm installation or build required on GitHub**. `CNAME` retains the existing custom domain.

For consistent maintenance, a dependency-free local generator creates the committed HTML from shared content:

```bash
node scripts/build-site.mjs
node scripts/test-site.mjs
python3 -m http.server 8000 --bind 127.0.0.1
```

Open http://localhost:8000/. Run the generator after changing `site/` or `VERSION`; do not hand-edit generated pages. Node 20+ is sufficient for generation and validation.

## Routes

| Route | Content |
| --- | --- |
| `/` | Editorial carousel, At a Glance, four collections, complete About Us and Contact Us |
| `/about/` | Corporate film, story, manufacturing, markets and development |
| `/products/womens-scarves/` | Women's Scarf: 35 products |
| `/products/womens-underwear/` | Women's Underwear: 30 products |
| `/products/womens-clothing/` | Women's Clothing: 30 products |
| `/products/girls-clothing/` | Girls' Clothing: 32 products |

Navigation links directly to these six pages; Contact Us links to `/#contact`. Legacy URLs remain as small static redirects with a clickable fallback:

- `/manufacturing/` → `/about/#manufacturing`
- `/development/` → `/about/#development`
- `/products/` → `/#collections`
- `/contact/` → `/#contact`

Only the six content pages are included in `sitemap.xml`.

## Project structure

- `VERSION` — release number, used in page metadata and CSS/JS URLs, not displayed in the footer
- `site/content.mjs` — shared category, carousel, company and timeline copy
- `site/contact.html` — shared Contact Us and copyright footer; update all six content pages through the generator
- `scripts/build-site.mjs` — shared layout, static galleries, redirects and sitemap
- `scripts/prepare-visual-assets.mjs` — reproducible import of supplied DOCX artwork and updated products
- `scripts/prepare-v2-assets.mjs` — V2 approved artwork import and source/output SHA-256 manifest
- `scripts/prepare-home-fonts.mjs` — local WOFF2 fonts and their licenses
- `scripts/test-site.mjs` — local reference, content, version and contact regression checks
- `scripts/test-browser.mjs` — real Firefox responsive and interaction checks
- `css/site.css`, `js/site.js` — presentation, navigation, carousel and lightbox
- `css/home-v2.css`, `js/home-v2.js` — isolated V2 home styling and collection image entrance
- `assets/images/home-v2/` — eight approved V2 images, responsive WebP variants and manifest
- `assets/fonts/` — self-hosted Bodoni Moda, DM Sans, Great Vibes and SIL OFL licenses
- `assets/images/visual/` — optimized artwork supplied in the Word document
- `assets/images/products/` — existing responsive product images
- `assets/images/site/` — official logo and actual corporate-video poster
- `assets/images/site/address-qrcode.png` — supplied, unmodified Baidu location QR code
- `assets/video/cotex-company.mp4` — full 58-second 1080p corporate film
- `VISUAL_ASSETS.md` — v0.4.1 source mapping and import notes
- `HOMEPAGE_V2.md` — current layout, asset mapping, typography and preservation rules
- `ASSET_INVENTORY.md` — historical 4-category source inventory
- `CHANGELOG.md` — release history and verification record

## Source materials and media

Originals are read-only and are not included in Git:

```text
/home/sophon/Downloads/CoTeX 网站 - 四个categories版本.docx
/home/sophon/Downloads/CoTeX网站-V2修改.docx
/home/sophon/Downloads/产品图片&视频&logo/
```

To re-import the visual artwork (requires `unzip` and `ffmpeg`):

```bash
node scripts/prepare-visual-assets.mjs \
  '/home/sophon/Downloads/CoTeX 网站 - 四个categories版本.docx' \
  '/home/sophon/Downloads/产品图片&视频&logo'
node scripts/build-site.mjs
```

To re-import V2 artwork (requires `unzip` and `cwebp`) and fonts (requires `curl`):

```bash
node scripts/prepare-v2-assets.mjs '/home/sophon/Downloads/CoTeX网站-V2修改.docx'
node scripts/prepare-home-fonts.mjs
node scripts/build-site.mjs
```

V2 images are resized/compressed only, never regenerated or mirrored. The design banner's transparency is preserved. All fonts are served from this repository; visitors do not need to connect to Google Fonts. The homepage-only stylesheet does not alter shared header, About, category or footer styling.

The source video and logo are byte-identical to the previous delivery, so their optimized website versions are reused. The complete video is H.264/AAC, 1920×1080, 58.048 seconds, 29,914,442 bytes, with fast-start metadata. Native controls support sound, seeking and fullscreen; no autoplay. `preload="none"` avoids downloading the video until the visitor requests playback.

Product galleries are generated as HTML, so images and full-size links also work without JavaScript. The generator reads actual JPEG dimensions for accurate responsive-image descriptors, including low-resolution originals; it does not upscale them. Image enlargement progressively enhances ordinary image links.

## Interaction and accessibility

The hero advances every six seconds with a 0.8-second crossfade. Its distinct image effects are silk drift, a restrained design/color reveal and a gentle light/forward movement. It pauses on mouse hover, keyboard focus, explicit pause, a hidden browser tab or scrolling out of view. Reduced-motion visitors get manual controls with no autoplay or animation. Mobile users can swipe left/right; arrow keys also navigate. Inactive slides are inert and excluded from accessibility navigation.

Collections have a one-time 1.025× to 1× image entrance, a 12px text fade-in and a 5px CTA arrow hover movement. No page-wide parallax is used. The About Us article retains its existing animation, spacing and heading hierarchy; it is not wrapped in another entrance effect. Contact information is rendered once per page.

The lightbox supports previous/next, left/right arrow keys and Escape, and restores focus on close. Contact links remain underlined, and there is still a blank line before GPS Coordinates. Layout and route checks cover small mobile through wide desktop sizes.

## Browser verification

Start the local server above and `geckodriver --port 4444` in another terminal, then:

```bash
node scripts/test-browser.mjs
```

The test requires Firefox and geckodriver, but no npm packages. It uses exact-width browser frames to bypass Firefox's minimum desktop window width. Screenshots are saved outside the repository to `/tmp/cotex-browser-checks/`. Set `SITE_URL` to test another origin; `WEBDRIVER_URL` and `SCREENSHOT_DIR` are also supported.

Collection-specific checks cover all four images at 320, 390, 767, 768, 1024, 1280, 1440 and 1920px. They verify full-width rendering, safe text positions, near-complete desktop composition, mobile product visibility, proportional sizing and no overflow. The test saves `collection-fit-*.png` and `collection-fitting.json` in its screenshot directory. Compare these browser captures with the approved source artwork; see `HOMEPAGE_V2.md` for sizing decisions and measured results.

Contact checks verify both new map URLs, QR loading and its 153px display footprint, exact caption, retained copyright and removal of the release label. Static tests check the original QR image's SHA-256 and preservation of all main content outside the shared footer. The QR was also successfully decoded from actual 390px and 1440px Firefox screenshots; its payload matches the supplied original, not a regenerated QR.

## Release workflow

1. Update `VERSION` and `CHANGELOG.md`.
2. Run the generator, static tests and browser checks; inspect the screenshots.
3. Review the diff, then commit the generated pages together with their source files.
4. Create an annotated `vX.Y.Z` tag and push the branch and tag.
5. Verify GitHub Pages reports `built` for the exact commit. Check the public HTML version, representative asset hashes, all content routes and video byte-range responses before announcing publication.

For v0.4.4:

```bash
git push --atomic origin main v0.4.4
gh api repos/SophonTec/cotex-china.github.io/pages/builds/latest
curl -I https://www.cotex-china.com/
```

If a push does not start a Pages build, first confirm that Pages still serves `main` at `/` and that the remote branch contains the intended release commit. Then request a build with `gh api --method POST repos/SophonTec/cotex-china.github.io/pages/builds`. Wait for the exact commit to deploy successfully and verify the public site; a successful Git push alone is not confirmation of publication.

To roll back, prepare and review a new revert commit on `main`, then push it. Do not rewrite shared branch history or move existing release tags.

## Double document tools

`https://www.cotex-china.com/tools/double/` serves the static document tool from
`~/cotex-china/cotex-pi-tool` (`SophonTec/pi-tool`, source commit
`2a11131e73a3b996647b26b67f0aee155ca00cb8`).

The deployed subtree contains password-encrypted HTML and generic third-party
`lib/` dependencies. First-party JS, CSS, company configuration, logos and stamps
are bundled inside the encrypted page; do not copy their plaintext files here.
All HTML pages discovered in the source project are protected by the same build.
The current application has one HTML page; its six document templates and PDF
previews run inside the unlocked page. Refreshing or reopening asks for the
password again. No password or unlock state is stored in cookies/browser storage.
Other website paths are unchanged.

The 2026-12-19 update improves scanned bill-of-lading extraction with word positions,
numeric bill numbers, container/seal recognition and port columns. OCR processes PDF
pages sequentially, limits image dimensions and releases page resources after use.
Password access, admin launch shortcuts and output archiving remain enabled.

The 2026-11-11 update includes merged quantity headers, unlabeled/missing totals,
missing invoice/date checks, default-term review warnings and cargo nature in
PDF/Excel. Parsing samples stop at the footer and ignore wrapped descriptions;
terms placed in the description column no longer become part of product names.
Excel exports remove the template’s extra TOTAL À PAYER cells.

To publish an update, run `node scripts/build-double-protected.mjs` with the shared
password on standard input (use a hidden prompt, never a command argument). An
optional first argument selects the source project directory. The builder bundles
and encrypts each page with PBKDF2-SHA256 (600,000 iterations) and AES-256-GCM,
verifies decryption, then replaces only `tools/double/`. Keep generic PDF/OCR
libraries at their existing paths. Never manually copy unprotected HTML into
this subtree. Verify the locked routes, wrong password, correct password,
Excel/PDF/OCR and the normal website before committing and pushing `main`.
The browser regression check is `python scripts/test-double-password.py URL`
(requires Playwright/Chromium; optionally set `CHROMIUM_EXECUTABLE`). It prompts
for the password without echoing it. Run `node scripts/test-site.mjs` for the
existing public pages.

The content gate uses static encryption on GitHub Pages, followed by server-side
tool authentication to open an archive session. Previously published files remain in repository history; the gate
does not revoke copies of the old public version.

## AM bill tool

`https://www.cotex-china.com/tools/ambill/` serves the private source repository
`SophonTec/ambill-tool`, checked out locally at `~/cotex-china/cotex-ambill-tool`
(source commit `d6a25e55e04618acbc883efb291845e5bddd6bc4`).

Run `node scripts/build-ambill-protected.mjs` with the shared password on standard
input using a hidden prompt. The optional first argument overrides the source
checkout. The builder inlines the application, CSS, company documents and seed
product data, encrypts each HTML page with PBKDF2-SHA256/AES-256-GCM, verifies the
round trip and publishes only encrypted HTML plus generic `lib/` files under
`tools/ambill/`. Never copy raw `js/`, `server.py`, local `data/`, or source Git
metadata into the public website. Passwords are not saved in the repository or
browser storage; reloading or reopening requires the password again.

The hosted application uses browser IndexedDB for products, drafts and invoice
history. Each user's browser keeps its own working data; the shared admin service separately archives usage and output files.
Product library backup/import is available in the application. `server.py` is
only for the source tool's optional local-file persistence mode and is not hosted.

Verify with `python scripts/test-ambill-password.py URL` (Playwright/Chromium,
optional `CHROMIUM_EXECUTABLE`, password entered at the hidden prompt), followed
by `node scripts/test-site.mjs`. The browser check covers the gate, 26 seed
products, quantity calculation, PDF export, OCR and persistence across unlocks.

The PI source checkout was renamed to `~/cotex-china/cotex-pi-tool`; the existing
`/tools/double/` URL and its published encrypted page remain unchanged.

## Internal tool administration

`/tools/admin/` is the public static login shell for the private `SophonTec/admin-tool`
project at `~/cotex-china/admin-tool`. All records and file bytes require server-side
administrator authentication at `https://erp.cotex-china.com/tools-admin-api/`.
No archive data, password hashes or backend configuration are published in Pages.
The independent `cotex-admin` service stores its SQLite database and files in
`/var/lib/cotex-admin`, separate from ERP. Passwords are entered through hidden
configuration prompts, never committed.

Both tool gates now verify a scoped archive session after decryption and retain it
only in page memory. Successful opening, output preview, export/download and AM
library backup are recorded. Files are archived before they are given to the browser;
network failures are shown to the user and stop that output operation. The same Blob
is archived and downloaded. Original input files are not automatically uploaded.
Notices in both tools explain this behavior. The admin UI displays Beijing time to
the second and supports filtering, previews, individual/bulk downloads and confirmed
file deletion; usage records remain after deletion. No historical local outputs can
be reconstructed. Tool passwords and existing URL paths are unchanged.

Stage the admin frontend with `python3 ../admin-tool/scripts/publish-static.py . ../cotex-pi-tool`.
Rebuild the two encrypted tools with their existing builders. Run backend tests and
`admin-tool/tests/browser_check.py` against an isolated temporary backend before
publishing. This integration check exercises both real tool UIs, archive byte equality,
all supported previews, batch download, date display, deletion, failure behavior and
mobile layout without sending test records to production.

The admin page also provides PI / AMBILL launch links. The admin password is retained;
links exchange a short-lived, single-use ticket for the selected tool's decryption key
and archive session. Tickets are immediately removed from URL fragments. Direct tool
visits still require their original passwords. No tool password is embedded in a link.

For every protected-tool rebuild, set `COTEX_TOOL_KEY_OUTPUT` to a new private path
outside this public repository. The builder writes a 0600 JSON file containing the
tool ID and ciphertext-fingerprint-to-key mapping. Before publishing the new HTML,
install that file with the private admin repository's `scripts/install-launch-keys.py`
into `/etc/cotex-admin/launch-keys/`. Keep prior keys for cached page versions. Never
commit or copy these exported keys into the website. The gate remains usable with
the original password if a shortcut expires or cannot be exchanged.
