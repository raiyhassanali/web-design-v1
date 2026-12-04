Build a single-page marketing website for a professional roofing company. Modern, high-contrast, editorial-industrial: near-black surfaces, a vivid spring-green accent, sharp 0px corners everywhere, large photography, and small monospace labels. Desktop-first but fully responsive.

Tech
• Single index.html with Tailwind (CDN) or plain CSS your call, but no build step required.
• Fonts from Google Fonts: Plus Jakarta Sans (500, 600) for everything, DM Mono (400) for small labels.
• Scroll-triggered reveals (fade + 20px rise, ~0.6s ease-out, staggered) via IntersectionObserver.
• Use Unsplash photo URLs for imagery (roofers on roofs, shingle/tile/metal roofs, storm damage, warehouses, suburban houses).

Design tokens
Token | Value
Ink/ card black | #0D0D0D
Elevated black | #262626
Accent green | #2BD47D
Accent green light | #34F491
Accent green deep | #115532/#082819 (gradient stops)
Page light | #FAFAFA, section light #EDEDED
Body text on dark | #D9D9D9
Muted text on light | #4D4D4D

Type scale: H1 72px / weight 500 / letter-spacing -0.04em / line-height 1.05. Section H2 40px / 600. Card title 20-28px / 600. Body 16px / 500. Micro-labels: DM Mono 12px, uppercase, letter-spacing ~0.08em, green on dark.
Border radius is 0 everywhere except small chips/pills (~10px) and avatar circles. This squareness is the signature of the design do not round the cards.
Buttons: solid rectangle (green #2BD47D with black text, or black with white text) + an attached square icon tile on the right holding a arrow, in the inverse colour. Hover: swap the two colours.
Eyebrow label: a small light-grey pill containing a tiny black square bullet + the section word ("About", "Services", "Why Us", "Reviews", "Blog", "FAQ").
Layout: max content width ~1240px, generous ~140px vertical section padding.

Sections, top to bottom
1. Sticky navbar - light bar, full width. Left: lowercase wordmark with a stylised glyph as the final character. Centre: About Services Blog Contact. Right: green "Get in touch" button with the arrow tile. Collapses to a hamburger + slide-down panel under 900px.
2. Hero - full-bleed photo (roofers working on a steep roof against blue sky), ~90vh, with a dark gradient scrim fading from the left. Left column: a small dark pill badge with a green dot ("Free roof inspections"), then a 3-line 72px headline about protecting what matters most, a 3-line supporting paragraph, and the green CTA button. Right column: three stacked frosted-glass cards (rgba(13,13,13,0.45) + backdrop-blur, 1px white-10% border), each with a small green icon, a bold title and two lines of body - e.g. Storm Damage Response / Licensed & Insured / 5-Star Rated Service. Along the bottom edge of the hero, an infinite horizontal marquee of white, 30%-opacity placeholder client logos.
3. About - two columns. Left: a photo with two overlaid dark translucent stat blocks - a big number + "+" in green, with a two-line caption beneath ("15 Years of experience", "900 Roofs repaired & replaced"); animate the numbers counting up on scroll. Right: eyebrow pill, 40px two-line heading, a short paragraph, and a black "About us" button.
4. Services - split header: eyebrow + large two-line heading on the left, a short paragraph + "All services" button on the right. Below, a 2x2 grid of black cards. Each card is a horizontal split: a photo on the left half with a small translucent square icon tile pinned to its bottom-left corner, and on the right a 20px white title, a 3-line grey description, and at the bottom a hairline divider with a green DM Mono uppercase category tag ("storm damage", "residential", "commercial"). Services: Storm Damage & Insurance, Roof Repair, Roof Replacement, Flat & Commercial Roofing. Hover: image zooms ~1.05 over 600ms.
5. Why us - bento grid (centred eyebrow + centred 40px heading first). Four tiles, two rows:
• Tall-ish green tile: a diagonal green gradient (#082B19 #2BD47D #34F491), a huge "10y" in white, a floating warranty-certificate graphic angled in the corner, and a title + line of copy at the bottom.
• Black tile: a photo on the left, and on the right three green check-circle bullets (licensed/bonded/insured, 15+ years, 900+ roofs) plus a green "Get in touch" button.
• Black tile with a huge "98" in white and "%" in green, plus a subtle green striped gradient bleeding in from the right; caption underneath.
• Black tile with a circular certification badge emblem and a title + caption.
6. Reviews - centred eyebrow + heading. Two infinite marquee rows of testimonial cards scrolling in opposite directions, with the whole block rotated about -3° so the rows sit on a slight diagonal and bleed off both edges. Each card: black #0D0D0D, avatar circle + name + DM Mono role/location, a row of green stars on the right, and a 3-line quote. Pause on hover.
7. Blog - eyebrow, 40px heading, paragraph, and a black "View all posts" button on the right. Below: an asymmetric 3-card layout - one large featured card on the left (tall image) and two smaller stacked cards on the right. Each: image, a small grey date chip in DM Mono, a 20px title, and a "Read more →" link that slides its arrow right on hover.
8. FAQ - centred eyebrow + 40px heading, then a stack of full-width black accordion rows. Closed: white question left, thin green + right. Open: icon becomes -, grey answer expands with a smooth height transition. First item open by default.
9. Footer - full-bleed #0D0D0D. Left: an oversized wordmark (~100px) with the final character rendered as a large green outlined circle, a two-line tagline, a row of small dark social chips (Instagram, LinkedIn, Facebook) with leading icons, and the green "Get in touch" button. Middle: "Our Contact" with three dark chips - location, phone, email - each with a small green icon. Right: "Pages" as two sub-columns of links. Hairline divider, then a bottom bar: copyright left, credit line right.

Notes
• Write your own plausible copy - headline about protecting homes, service descriptions, six testimonials from homeowners/property managers in different neighbourhoods, three blog titles, four FAQs.
• Keep the alternating rhythm: light page background, with services/why/reviews cards and the footer as black blocks.
• Accessibility: visible focus rings, prefers-reduced-motion disables marquees and reveals, semantic landmarks, alt text on every image.

Send me a live preview link once complete
```[cite: 1, 2, 3]
