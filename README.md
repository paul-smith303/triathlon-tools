# Triathlon Calculator Suite

Science-based triathlon calculators for [pain-caves.com](https://pain-caves.com). Built as static HTML — no backend, no dependencies, deployable anywhere.

## Tools

| File | Description |
|---|---|
| `index.html` | Landing page linking all tools |
| `pace-calculator.html` | Race pace calculator + gear savings + weather adjustment |
| `research.html` | Research citations and methodology page |

## Deploy to Cloudflare Pages

1. Fork or push this repo to your GitHub account
2. Go to [Cloudflare Pages](https://pages.cloudflare.com)
3. Connect your GitHub account → select this repo
4. Build settings: **Framework preset: None**, build command: blank, output directory: `/`
5. Deploy — live in ~30 seconds at `your-repo-name.pages.dev`
6. Add a custom domain (e.g. `tools.pain-caves.com`) in Pages → Custom Domains

## Deploy via FTP (WordPress)

Upload all three files to your server, then embed in a WordPress page using:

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

No build step needed. Just open any HTML file directly in a browser, or run a simple local server:

```bash
npx serve .
# or
python3 -m http.server 8000
```

## Calculator models

- **Swim**: Critical Swim Speed (CSS) methodology — Olbrecht, Wakayoshi et al.
- **Bike**: Newton's method physics solver `P = (½·CdA·ρ·v² + Crr·m·g)·v/η`
- **Run**: Threshold pace with distance-specific multipliers — Daniels, Coggan, Vleck et al.
- **Heat**: Non-linear duration-scaled penalty with Parton & Logan daily temp curve
- **Aero**: CdA delta model from wind tunnel data — Chung, Lukes et al.
- **Shoes**: Running economy improvement — Hoogkamer et al. 2018

Full citations: [research.html](research.html)

## Branding

Currently using USA Triathlon design system colors:
- Navy: `#003B5C`
- Blue: `#00A3E0`  
- Red: `#E4002B`
- Background: `#f0f4f7`
- Fonts: Barlow Condensed (headings) + Source Sans 3 (body)

Rebrand in progress for pain-caves.com deployment.
