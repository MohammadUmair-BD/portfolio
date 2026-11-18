# Muhammad Umair — Portfolio

A personal portfolio with two ways in:

- **Explore my world** (`/explore`): a low-poly 3D developer room. Each object opens a section, and Miso the cat gives a guided tour and answers questions.
- **Quick view** (`/quick`): a fast, static, one-page resume that works without WebGL or JavaScript.

Built with Next.js 16, React 19, Three.js (React Three Fiber), GSAP and Tailwind CSS 4. It runs free on Vercel, with an optional free Neon Postgres database. No paid APIs are used.

## Run it locally

Requirements: Node.js 20+ and npm.

```bash
npm install
cp .env.example .env.local   # then fill in what you need (all optional)
npm run dev                  # http://localhost:3000
```

| Command | What it does |
|---|---|
| `npm run dev` | Development server |
| `npm run build` / `npm start` | Production build and server |
| `npm test` | Chat matcher and API tests (Vitest) |
| `npm run lint` | ESLint |
| `npm run resume:pdf -- --overwrite` | Regenerates `public/Muhammad_Umair_Resume.pdf` from the profile data, **replacing the hand-made resume** (needs Chrome or Edge; set `BROWSER_PATH` if it isn't found). Without `--overwrite` it refuses. |

## Deploy to Vercel

1. Push this repo to GitHub.
2. In Vercel, choose **Add New → Project**, import the repo, and keep the defaults (it detects Next.js).
3. Optional: in **Storage**, add a **Neon** Postgres database (free tier). Vercel sets `DATABASE_URL` for you. The tables are created automatically on first use.
4. In **Settings → Environment Variables**, add `ADMIN_PASSWORD` (12+ characters) and `SITE_URL` (your Vercel URL).
5. Redeploy. Every later `git push` deploys automatically.

## Updating your resume data (re-import)

All site content and the chat answers come from **`data/profile.json`**. Nothing is hard-coded elsewhere. The downloadable PDF is your own resume file, kept separately.

1. Edit `data/profile.json`, for example a new job, project or skill. Dates use `YYYY-MM`, and `"end": null` means a current job.
2. If your resume changed, copy the new PDF over `public/Muhammad_Umair_Resume.pdf`. Keep the site data and the PDF saying the same things.
3. Run `npm test`, then commit and push.

Useful switches inside `profile.json`:

- `site.showPhone`: shows the `phone` number on the site, in the chat and in the PDF. Set it to `false` to hide the number everywhere.
- `site.pronouns`: how the cat refers to you (currently he/him/his). Remove it to have the cat always use your first name.
- `site.catName`: the cat's name.
- `availability`, `workPreferences.remote`, `workPreferences.relocation`: what the cat says when asked "is he available?", "remote?" or "would he relocate?". Set any of them to `null` and the cat says it doesn't know instead of guessing.
- `links.linkedin`, `links.github`: shown on the site and in the chat when filled in.

There is deliberately no resume-upload page. On serverless hosting, uploaded files don't persist, and editing one JSON file is simpler and reviewable in git.

## Admin page (`/admin`)

Log in with `ADMIN_PASSWORD`. It needs `DATABASE_URL`. On this page you can:

- See questions the cat couldn't answer. Only the question text and time are stored.
- Add **custom answers**: comma-separated trigger phrases plus an answer. They're checked before the built-in intents.
- Read contact-form messages.

## How the chat works

`POST /api/cat/ask` → `lib/cat/rule-responder.ts`. It runs entirely without AI:

1. The question is normalized (lowercased, punctuation removed) and filler words are ignored.
2. Every intent is scored using weighted keywords and phrases. One-letter typos, and swapped letters like "laravle", are tolerated on words of 5+ letters.
3. The best intent wins if it passes the confidence threshold. Otherwise the professional fallback is used, and the question is logged.
4. Replies are built from `profile.json`.

To teach it new technology names, edit `config/skill-aliases.ts`. Skills that aren't listed but have a close relative (JavaScript → React, jQuery…) are in `config/skill-related.ts`.

The matcher sits behind the `CatResponder` interface (`lib/cat/types.ts`). To add an AI responder later, implement that interface and swap it in `lib/cat/index.ts`. The frontend doesn't change.

The endpoint is rate limited to 30 questions per minute per IP. The limit is held in memory, so it's best effort on serverless, and questions are capped at 300 characters.

## How the room works

- **The door:** every new visit starts outside a door with a "Welcome" plaque. The visitor knocks (with a sound, if sound is on), the door swings open, and the camera walks in. If they leave for Quick view and come back in the same browser tab, they skip the door and start inside. This uses `sessionStorage`.
- **Looking around:** the visitor stands in one spot and turns their head by dragging (mouse or finger), with the on-screen mouse-and-arrows pad, or with the keyboard arrow keys. Plain mouse movement never turns the view, so clicking objects is always safe. A press that moves more than 6 px counts as a drag, not a click. Turning is limited to 65° left and right, 14° up and 22° down. Change `STAND` and `LOOK_LIMITS` in `lib/scene-layout.ts`.
- **The intro board:** the board on the back wall shows your name, headline and location. Its text is real HTML laid over the 3D board, so people can select it, screen readers can read it and search engines can index it.

## Editing the tour dialogue

The tour is defined as data in **`lib/tour.ts`**. Each step has a `target` object, a `line`, and a `camera` view. Keep the lines built from `p` (the profile) so they stay true when your data changes. Object positions, the cat's standing spots, and camera close-ups live in `lib/scene-layout.ts`. Move an object there and everything that depends on it follows. Jump arcs are computed at runtime.

## Swapping the cat for a GLB model

The cat is split into a **brain** and a **body**:

- `components/explore/cat-brain.ts` holds the state (`sleep`, `wake`, `idle`, `walk`, `jump`, `sit`, `talk`, `wave`, `swat`), position, heading and movement.
- `components/explore/Cat.tsx` is the primitive-shape body, which reads the brain every frame.

To use a rigged `.glb`:

1. Put the file in `public/models/cat.glb`.
2. Create `CatGLB.tsx`. Load the model with `GLTFLoader` from `three/examples/jsm/loaders/GLTFLoader.js`, and drive its `AnimationMixer` from `brain.state` (map each state to a clip), copying `brain.position` and `brain.heading` onto the model each frame.
3. Render `<CatGLB brain={brain} … />` instead of `<Cat … />` in `components/explore/World.tsx`.

## Security

- **Injection:**
  - The contact form, chat and admin answers reject HTML tags, `javascript:`/`data:` URLs and encoded variants of them (`lib/security.ts`).
  - Input is normalized and stripped of invisible control characters.
  - React escapes all output, and every SQL query is parameterized.
- **Requests:**
  - The APIs accept only small JSON bodies.
  - Cross-site requests (another website posting to yours) are refused.
  - Rate limits apply per IP: chat 30/min, contact 5/min.
  - Bot submissions are dropped silently, using a hidden field plus a minimum fill time.
- **Admin:**
  - The password must be 12+ characters and is compared in constant time.
  - 5 wrong passwords lock that IP out for 15 minutes.
  - Responses are never cached, and the page isn't indexed.
- **Headers:** set in `next.config.ts`:
  - A Content Security Policy where everything loads from this site only, and no framing.
  - `nosniff`, a strict referrer policy, HSTS and a locked-down Permissions-Policy.
  - No `X-Powered-By`.
  - If you later show project images hosted elsewhere, add their domain to `img-src` in the CSP.
- **Errors** return generic messages. Details go to the server log only.
- **Tests:** `tests/security.test.ts` sends real attack payloads to every endpoint.

## Privacy and accessibility notes

- Visitor memory (visited, tour done, last section) lives only in `localStorage`. There's no tracking or cookies.
- `prefers-reduced-motion` turns camera swoops into cuts and makes the cat fade between spots.
- Every room object is also a real button in the bottom dock, which helps keyboard, screen-reader and touch users. Dialogs trap focus and close with Esc.
- Rendering pauses when the tab is hidden, and the pixel ratio is capped at 2.
