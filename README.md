# Stephin Liji — Portfolio

Personal portfolio for **Stephin Liji**, Generative AI engineer based in Kannur, Kerala.
A dark, cinematic, single-page site built around one idea: **"Denoised."**
Image and video models start from noise and clean it up step by step; the site does the same with my portrait, my projects and its opening scene.

- **Type:** static site (plain HTML, CSS and JavaScript, no build step, no framework)
- **Files:** `index.html` (everything) + `portrait.webp` (cut-out portrait, black and white, transparent background)
- **Hosting:** Vercel (or any static host)
- **External requests:** Google Fonts only. No analytics, no trackers, no libraries.

---

## Run it locally

Open `index.html` in a browser. If the portrait doesn't show (some browsers block local files), run a tiny server in this folder:

```bash
python -m http.server 8000
# then open http://localhost:8000
```

## Deploy (Vercel)

- **GitHub route:** push this folder to a repo → Vercel → Add New → Project → import repo → Framework preset **Other**, no build command → Deploy. Every push redeploys.
- **CLI route:** `npx vercel` then `npx vercel --prod` in this folder.
- **Custom domain:** Vercel → Project → Settings → Domains → add domain → copy the DNS records to your registrar.

---

## Page structure (top to bottom)

| # | Section | id | What it does |
|---|---|---|---|
| — | Preloader | `#pre` | Portrait resolves out of static (step 0 → 50). Then two buttons: **Enter with sound** / **Enter quietly**. |
| — | Opening scene | `#intro` | WebGL metaballs: grey blobs merge into one lit sphere. Interactive (see below). One line of text with links to Work and About. |
| — | Hero | `#hero` | Wobbling amoeba, cycling greeting (Malayalam / English / Hindi), name, role line, tags, denoising portrait. |
| — | Tool marquee | `.marq` | Scrolling strip of tool names. |
| 01 | About | `#about` | Bio, facts list, "Engineering / Generative media" split. |
| 02 | Work | `#work` | 4 projects, each with an animated pixel diagram. |
| 03 | Experience | `#exp` | White Fox Media, Technovalley internship, B.Tech. |
| 04 | Lab | `#lab` | Slider that walks the portrait through 50 denoising steps. |
| 05 | Toolkit | `#stack` | Skill groups, certifications, Springer publication. |
| 06 | Contact | `#contact` | Email, copy-email button, LinkedIn, GitHub. |

Always-on UI: top nav (`#top`, blend mode difference), bottom status chips (`#status`: live Kannur clock in IST, sound toggle), film grain overlay (`.grain`).

---

## Interactions

**Opening metaballs (`#intro`)**
- Blobs merge into one sphere ~3 s after entering.
- A small blob follows the pointer and melts into the sphere when close.
- Click / tap bursts the sphere apart; it springs back together.
- Light direction follows the pointer.
- Scrolling down splits the blobs apart again.
- No WebGL → a CSS shaded circle (`#blobFallback`) is shown instead.

**Hero**
- Amoeba (`#amoeba`, 2D canvas) reaches toward the pointer and jiggles when tapped.
- Hovering the portrait briefly re-noises it.

**Lab** — range input `#steps` (0–50) redraws the portrait at that step.

**Sound** — every click/hover sound only plays when music is on.

---

## Background music

There is **no audio file**. Music is generated live with the Web Audio API (`const music` near the end of the script):
- Slow 4-chord pad (detuned saw waves through a low-pass filter), sub bass, random soft triangle plucks, convolution reverb built from noise.
- Starts only after a click (browsers block autoplay) — that's why the preloader asks.
- Pauses when the tab is hidden.
- `music.blip(freq)` plays short UI sounds.

To use a real track instead: add an `<audio src="music.mp3" loop>` element, and call `.play()` / `.pause()` inside `music.start()` / `music.stop()`. Only use music you own or have a licence for.

---

## Where to edit content

Almost all content lives in arrays at the top of the `<script>` near the end of `index.html`:

| What | Where |
|---|---|
| Marquee tool names | `const tools=[...]` |
| Projects | `const projects=[...]` — fields: `no`, `t` (title), `yr`, `viz` (`media` / `fix` / `face` / `cctv`), `p` (summary), `li` (bullets), `tags` |
| Skill groups | `const groups=[...]` |
| Greetings | `const greets=[...]` |
| Bio, facts, experience, certifications, contact | Plain HTML in each `<section>` |
| Colours | CSS variables in the first `<style>`: `--bg`, `--bg2`, `--ink`, `--mute`, `--line`, `--hot` (accent `#ff4d2e`) |
| Fonts | Google Fonts link in `<head>`: Archivo (variable width), JetBrains Mono, Noto Sans Malayalam, Noto Sans Devanagari |

**Adding real project footage:** replace a project's `<canvas data-viz>` with a `<video autoplay muted loop playsinline src="...">` (5–10 s, silent, MP4, ideally under 3 MB) and drop the matching `viz` entry.

---

## Code map (`index.html`)

Each section is a `<style>` block followed by its HTML. All JavaScript is in one block at the end, in this order:

1. Content arrays → rendered with `map().join('')`
2. `denoise(ctx, W, H, t)` — draws the portrait at step `t` (0 = noise, 1 = clean): pixelation + random static. Used by preloader, hero, lab.
3. Preloader loop and `enter(withSound)`
4. Hero portrait reveal and hover effect
5. Amoeba (2D canvas, 72-point blob, pointer pull)
6. Intro metaballs (WebGL fragment shader):
   - Raymarched signed distance field, 1 centre sphere + 5 satellites + 1 pointer blob, combined with smooth-min
   - Uniforms: `R` resolution, `T` time, `M` merge 0→1, `L` light, `P` pointer position, `PS` pointer strength
   - Rendered at ~60 % resolution for speed; grain hides the softness
7. Greeting rotator, IST clock, scroll reveals (`IntersectionObserver` on `.rv`)
8. Lab slider
9. Project pixel animations (only drawn while visible)
10. Copy-email button
11. `music` (Web Audio) and sound toggle

## Performance and accessibility

- Canvases only animate while on screen.
- `prefers-reduced-motion` turns off animation, merges the sphere instantly and shows reveals at once.
- All canvases have `role="img"` and an `aria-label`; buttons have 44 px touch targets; focus outline in accent colour.
- Tested at 1440 px and 390 px wide with no console errors and no sideways scrolling.

---

## To do

- [ ] Real footage/screenshots for the 4 projects
- [ ] Showreel section with 4–8 AI video clips
- [ ] Favicon and social preview image (`og:image`) for link previews
- [ ] Instagram / YouTube / Behance links if wanted
- [ ] Decide: keep the amoeba, or let the opening sphere be the only blob
- [ ] Custom domain

## Credits

Design and code are original. Inspired in spirit (not copied) by award-winning portfolios on Awwwards.
Portrait: own photo, background removed. Music: generated in the browser.

© 2026 Stephin Liji
