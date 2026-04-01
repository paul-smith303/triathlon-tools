# Triathlon Calculator Suite — USA Triathlon

Science-based triathlon calculators built for USA Triathlon. Static HTML — no backend, no dependencies, deployable anywhere.

## Tools

| File | Description |
|---|---|
| `index.html` | Landing page linking all tools |
| `pace-calculator.html` | Race pace calculator + gear savings + weather adjustment |
| `research.html` | Research citations and methodology page |

## Deploy to Cloudflare Pages

1. Go to [Cloudflare Pages](https://pages.cloudflare.com)
2. Connect GitHub → select this repo
3. Build settings: **Framework preset: None**, build command: blank, output directory: `/`
4. Deploy — live in ~30 seconds

## Deploy via FTP (WordPress / CMS)

Upload all three files to your server, then embed in a page using:

```html
<iframe 
  src="https://yourdomain.com/tools/pace-calculator.html" 
  width="100%" 
  height="950px" 
  frameborder="0"
  style="border:none;">
</iframe>
```

## Local development

No build step needed. Open any HTML file directly in a browser, or:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Calculator models

- **Swim**: Critical Swim Speed (CSS) — Olbrecht, Wakayoshi et al.
- **Bike**: Newton's method physics solver `P = (½·CdA·ρ·v² + Crr·m·g)·v/η`
- **Run**: Threshold pace with distance-specific multipliers — Daniels, Coggan, Vleck et al.
- **Heat**: Non-linear duration-scaled penalty with Parton & Logan daily temp curve
- **Aero**: CdA delta model from wind tunnel data — Chung, Lukes et al.
- **Shoes**: Running economy improvement — Hoogkamer et al. 2018

Full citations: [research.html](research.html)

## Branding

USA Triathlon design system:
- Navy: `#003B5C`
- Blue: `#00A3E0`
- Red: `#E4002B`
- Background: `#f0f4f7`
- Fonts: Barlow Condensed (headings) + Source Sans 3 (body)

## Notes

This is the USAT-branded version. A separate consumer rebrand for pain-caves.com is maintained in a forked repository.
