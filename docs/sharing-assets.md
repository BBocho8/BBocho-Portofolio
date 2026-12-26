# Portfolio sharing assets

One card per page, 1200 × 630, JPEG at quality 88, stored in public/social/. They use the portfolio's navy and mint and existing photos or product screenshots.

| Page | Asset | Reference | Made with |
| --- | --- | --- | --- |
| / | public/social/portfolio-v2.jpg | src/assets/hero-striker.webp | sharing-card.html |
| /work/my-annotator/ | public/social/my-annotator-v1.jpg | src/assets/annotator-video.webp | imagegen, 2026-10-07 |
| /work/qivoa/ | public/social/qivoa-v2.jpg | src/assets/qivoa.webp | sharing-card.html |
| /work/clubsitekit/ | public/social/clubsitekit-v1.jpg | src/assets/clubsitekit.webp | imagegen, 2026-10-07 |

[sharing-card.html](sharing-card.html) draws a card from the real picture and real fonts. To make one, open it with `?card=portfolio` or `?card=qivoa` in a 1200 × 630 window and save a screenshot as JPEG. Use it for new cards: the text stays editable, and photos and screenshots stay exactly as they are.

The HTML entries declare the images in Open Graph and Twitter large-image metadata, with matching image descriptions and dimensions. Prerendering associates the same images with the page's JSON-LD. The homepage author image continues to represent the author, while each case study includes its sharing card and product image.

Versioned filenames give each image a new URL. For a future replacement, increment the version and update both metadata references. After deployment, inspect the public page and image URLs; platform preview caches may need refreshing.

The SEO build check verifies separate images for all pages, actual JPEG signatures and dimensions, file size, matching metadata, and JSON-LD image references. Protocol reference: https://ogp.me/.

## Generation prompts

### my-annotator

Reference: src/assets/annotator-video.webp

```text
Use case: ads-marketing.
Asset type: a finished Open Graph social sharing card, landscape aspect ratio 1200:630 (1.905:1), designed to be read at small thumbnail sizes.
Visual system: Brice Braquin's portfolio uses deep navy #1F2739, mint #72FFC9, warm white #F4F4F4, and muted cool gray #C9D0DC. Use clean Outfit-like geometric sans-serif headlines and Inter-like supporting text. Editorial, restrained, precise. Flat straight-on composition; no angled devices, perspective mockups, busy textures or generic code symbols.
Layout: generous approximately 60px safe margins on a 1200px-wide card. Text in the left half with clear hierarchy, reference photograph or screenshot framed in the right half. A small mint eyebrow at the upper left and a subtle thin footer rule. Keep all new text perfectly sharp, spelled exactly, and away from edges. Only use the exact display text provided. Do not add logos, icons, metrics, claims or URLs besides the provided text.
Important image invariants: reuse the provided reference image as photographic/screenshot content, preserve the people, identity, real UI, framing content, colors and labels. Treat it as an embedded real image, not a prompt to invent a replacement. No fabricated interfaces or altered screenshot contents. Cropping to fit its card window is acceptable.
Primary request: Create a project case-study sharing card for My Annotator, built by Brice Braquin. Reference image 1 is the real My Annotator football telestration screenshot. Preserve and embed this exact screenshot as a large rounded rectangular panel occupying the right half, wide enough that the football video and annotation arrows are recognizable at thumbnail size. Do not redraw players, annotations or interface controls. Place the screenshot panel slightly lower than the eyebrow so the text and screenshot align around the center.
Exact display text, hierarchy:
Eyebrow: "CASE STUDY"
Large project name on two lines: "My" / "Annotator"
Subtitle, mint on two lines: "Football video" / "analysis."
Supporting text, gray on two lines: "From side project" / "to paid product."
Footer left: "Built by Brice Braquin"
Footer right: "bbocho.com"
Export intent: one opaque complete sharing image at 1200 × 630 if possible, landscape.
```

## New case study sharing cards

ClubSiteKit also uses public/social/my-annotator-v1.jpg as a style reference. The product screenshots remain the original WebP files in the case study pages; the generated compositions are used only as sharing cards.

### clubsitekit

Product reference: src/assets/clubsitekit.webp

```text
Create one finished Open Graph case study sharing card, landscape 1200:630 (1.905:1). Use reference image 1 ONLY as the design-system reference: deep navy #1F2739, mint #72FFC9, white #F4F4F4, fog gray #C9D0DC, bold clean Outfit-like geometric sans-serif headlines, restrained straight-on editorial layout, rounded screenshot window on the right, mint eyebrow at upper left, thin footer rule near the bottom, generous 55-60px safe margins. Do not reuse the football image or any My Annotator text from reference 1. Reference image 2 is the actual product screenshot to embed inside the right-side window. Preserve the existing screenshot contents; do not invent product interfaces, numbers or claims. Cropping the screenshot is fine. Keep all specified text legible and away from the screenshot. Only include the exact display text below, plus existing text within the screenshot. No icons, mockup devices, extra branding, ornament or invented metrics. Footer exactly "Built by Brice Braquin" on the left and "bbocho.com" on the right. Opaque background.
Project ClubSiteKit. Exact text:
Eyebrow: "CASE STUDY"
Large white headline on two lines: "ClubSite" / "Kit"
Mint subtitle on two lines: "Websites for" / "football clubs."
Gray supporting text on two lines: "From my club" / "to a product."
Use the ClubSiteKit screenshot in the right-side window, with its green club-site visual and SVE Mendig demo visible. Use a 45% text / 55% screenshot split.
```
