# sensei

[![CI](https://github.com/amantibrewal310/sensei/actions/workflows/ci.yml/badge.svg)](https://github.com/amantibrewal310/sensei/actions/workflows/ci.yml)

An AI tutor that **narrates a lesson while drawing it on a whiteboard**. You type a topic; it plans
an outline, then works through it a page at a time — speaking, sketching a diagram beside itself, and
showing code where code is the honest answer. You can interrupt in text, and jump to any page from
the outline at any point.

> Status: early build.

## Demo

![The first page of a rate-limiting lesson: the board draws itself panel by panel while the caption narrates it](docs/demo.gif)

Thirty silent seconds of the first page. The
[full recording (5 min, with narration)](https://github.com/amantibrewal310/sensei/releases/download/demo/rate-limiter-demo.mp4)
is the honest version: a nine-page outline planned from the words "rate limiting", each page's
board drawn beat by beat while the voice explains it, and the code pane typing out `allow()`
beside the diagram it implements.

### Launch video

[![The launch video's last beat: a draw-panel block with no coordinates in it, beside the flow lib/render.ts drew from it](docs/launch.jpg)](https://github.com/amantibrewal310/sensei/releases/download/launch-video/sensei-launch.mp4)

[Twenty-three seconds, with music.](https://github.com/amantibrewal310/sensei/releases/download/launch-video/sensei-launch.mp4)
Nobody redrew the board for it. Its shapes come from running `lib/layout.ts` and `lib/render.ts` on
real blocks and exporting tldraw's own SVG for each one. It was made with the `/brag` skill and
[Hyperframes](https://hyperframes.heygen.com/); `.claude/skills/brag-slim` is the lighter version
of that skill, checked in here. Music is "Happy Beats / Business Moves Vol. 12" by Sascha Ende
([ende.app](https://ende.app/en)), CC BY 4.0.

### RAG teaser

[![A RAG lesson's board: the indexing path and the query path as two panels, beside the retrieve() code card](docs/rag-teaser.jpg)](https://github.com/amantibrewal310/sensei/releases/download/rag-teaser/sensei-rag-teaser.mp4)

[Eighteen seconds on how RAG works.](https://github.com/amantibrewal310/sensei/releases/download/rag-teaser/sensei-rag-teaser.mp4)
The board draws the indexing path, then the query path, while the caption explains each step, and
`retrieve()` types out in four lines. Made the same way as the launch video. Music is "Happy Beats /
Business Moves Vol. 10" by Sascha Ende ([ende.app](https://ende.app/en)), CC BY 4.0.

## What makes it interesting

**The model never picks a pixel.** Everything that broke about earlier versions — diagrams drawn on
top of themselves, boxes too narrow for their own labels, content sliced off at a frame's edge — came
from asking an LLM to do spatial arithmetic, which is the thing it is worst at. So the work is split
down the middle:

- **The LLM owns meaning.** Per beat it names a _relationship_: these three things flow into each
  other, these are peers, this is a container and these go inside it, these two sit opposite each
  other. That's the whole vocabulary ([`lib/blocks.ts`](lib/blocks.ts)) and there is not a coordinate
  in it.
- **Code owns geometry.** [`lib/render.ts`](lib/render.ts) turns those relationships into rectangles:
  whether a chain reads across or down, how wide a box has to be for its longest word, where a row
  wraps, when a panel flows into a second column. [`lib/layout.ts`](lib/layout.ts) sizes the grid
  tracks to whatever the panels ended up holding.

Overlap and overflow aren't prevented any more — they're **unrepresentable**. A panel is derived from
its contents, so content cannot outgrow it. There is no collision packer, because there is nothing
left to repair.

The measurements are checked against tldraw's own constants rather than eyeballed
([`lib/measure.ts`](lib/measure.ts)). Being four pixels short there is the difference between "low
memory" and "low / memor / y".

**One topic per page.** A lesson on rate limiting is an outline of eight pages — why, what a limiter
must guarantee, then a page each for fixed window, sliding window log, sliding window counter, token
bucket, leaky bucket, and how to choose. Each page gets an empty canvas and two or three panels.
Cramming all of it onto one board is what made the old version unreadable. The outline is live from
the moment the plan lands, so you can skip ahead to the algorithm you came for and come back to
compare; a page you have already seen returns exactly as you left it.

**Speech and drawing move in lockstep.** The teacher emits one NDJSON beat per line — a sentence,
then the single thing that sentence just described — and beats are applied in order as they stream.
A sentence's shapes are drawn _while it is being spoken_, but the next sentence waits for the last
one to finish.

```
{"type":"speak","text":"A token bucket holds tokens. It adds a new token at a fixed rate."}
{"type":"draw","panel":"bucket","what":"the bucket as a container holding three tokens"}
{"type":"speak","text":"In code it's four lines: refill by elapsed time, then spend one."}
{"type":"code","label":"allow()","lines":["tokens = min(cap, tokens + r * elapsed)","if tokens < 1:","  return False","tokens -= 1","return True"]}
```

Shapes are revealed one at a time, so the picture appears the way a person would draw it. The camera
follows: it zooms to the panel being drawn into and pulls back to the whole page at the end.

**Code is not on the whiteboard.** It used to be drawn as one text shape per line inside a frame,
which meant it inherited every constraint the canvas has and deserved none of them — it couldn't be
selected or copied, couldn't scroll, and competed for panel width with the diagram explaining it. It
now renders as HTML ([`components/CodeCard.tsx`](components/CodeCard.tsx)), typed out a line at a
time, and comes straight from the teacher rather than through a second model.

**The lesson is a stream beside the board.** Everything the teacher says and shows lands in one
column, in the order it happened ([`components/LessonStream.tsx`](components/LessonStream.tsx)). The
sentence being spoken is the largest text there, in the serif, and the earlier ones recede. A
snippet sits directly under the sentence that introduced it, and a question you ask stays in the
stream where you asked it. The outline is a row of boxes in the header, one per page, and the
current title opens the full list.

## Architecture

A single Next.js app. The browser holds session state and drives the loop; the server is stateless
route handlers.

```
Browser (React) ── drives the teaching loop
  ├─ POST /api/plan       → the outline: what pages this lesson has (once)
  ├─ POST /api/board      → one page's panels on a grid (once per page, on entry)
  ├─ POST /api/teach (SSE)      → NDJSON beats for one page
  ├─ POST /api/draw-panel (SSE) → blocks for ONE panel — relationships, no coordinates
  ├─ POST /api/speak            → narration audio for one sentence
  ├─ POST /api/lessons          → save a page as it finishes (no model call)
  └─ GET  /api/lessons/[id]     → replay one, with no call to Anthropic at all
lib/render.ts   ── blocks → placed shapes. The only thing that picks a coordinate.
lib/layout.ts   ── grid tracks sized to what the panels actually hold.
lib/guard.ts    ── withGuard: approved? under the rate limit? under the caps?
lib/limits.ts   ── the whole spending policy, in three numbers.
Canvas (tldraw) ◄── one tldraw page per lesson page; panels are frames
Speaker         ◄── OpenAI TTS, played back one sentence at a time
```

- **Reasoning:** Claude (`claude-opus-5`) plans the outline, designs each page's board, teaches, and
  chooses each beat's layout. Every call logs its token usage and cost; the system prompts are
  cached, which is most of what a lesson would otherwise cost.
- **Canvas:** [tldraw](https://tldraw.dev). Frames clip their children, so a panel physically cannot
  spill onto its neighbour; shape ids are derived from where they belong, so a panel can grow and be
  re-placed without the board flickering.
- **Narration:** OpenAI text-to-speech, synthesised a few beats ahead of when it is due.
- **Replay:** a taught lesson is written down as it is taught — the outline, each page's board, and
  the ordered beats with the blocks each one drew. Replaying reads those back and runs them through
  the same renderer, so a demo does not depend on an API call succeeding on someone else's wifi.
  Blocks are already the source of truth, which is the only reason this is storage rather than video.
- **Access:** Google sign-in (Auth.js) over Neon Postgres. Signing in is not being let in — a new
  account lands as `pending` and an administrator approves it, because every route past that point
  spends money. Sessions live in the database rather than in a JWT, so an approval takes effect on
  the next page load instead of on the next sign-out.

Used under the tldraw SDK license, which requires the "Made with tldraw" watermark to remain on the
canvas — and, in production, a license key: the SDK unmounts itself in unlicensed production builds.
The free tier's key (`NEXT_PUBLIC_TLDRAW_LICENSE_KEY`) keeps the watermark and is enough for a
pilot.

## The interface

Ink on paper, and the board is the product: the chrome is warm neutrals and one accent, and the
canvas keeps its paper in both light and dark because the lesson is drawn in black ink. Page
titles, the topic and the spoken caption are set in a serif — that is the lesson's voice — while
labels, counts and status are sans, and code is mono in a pane of its own.

Tokens live in [`app/globals.css`](app/globals.css) as one `light-dark()` value each, so a theme is
one definition rather than two that drift, and `<html data-theme>` overrides the system preference
before first paint. What every token means, and which rules are not negotiable, is written down in
[`design-system/sensei/MASTER.md`](design-system/sensei/MASTER.md).

## Getting started

```bash
npm install
cp .env.local.example .env.local   # add your keys
npm run dev                        # http://localhost:3000
```

```
ANTHROPIC_API_KEY   # planning, teaching, and layout
OPENAI_API_KEY      # narration (text-to-speech)
DATABASE_URL        # Neon Postgres — accounts, approvals, spend
AUTH_SECRET         # signs the session cookie — npx auth secret
AUTH_GOOGLE_ID      # Google OAuth client (Web application)
AUTH_GOOGLE_SECRET
ADMIN_EMAIL         # approved on sign-in; approves everyone else
RESEND_API_KEY      # the "someone is waiting for approval" email
NEXT_PUBLIC_TLDRAW_LICENSE_KEY   # tldraw's production gate — free tier keeps the watermark
```

`lib/env.ts` validates all of it at boot and names what is missing and what it was for, rather than
letting an unset key surface later as somebody else's 401. Full walkthrough of where each value
comes from: [`docs/setup.md`](docs/setup.md).

Voice is **output only**. The app never requests microphone access and there is no barge-in — you
interrupt by typing, which cuts the narration off mid-sentence. There is no "enable voice" switch:
the lesson simply talks. (A "turn on sound" button appears only if the browser blocks autoplay,
which happens when `/learn` is opened directly rather than reached from the home page.)

## Tests

```bash
npm test        # geometry, the five routes, and the session hook
npm run typecheck
npm run lint
npm run format  # prettier; CI runs format:check
```

CI runs all of it plus `npm run build` on every push and pull request, on the Node version in
`.nvmrc`.

The geometry guarantees are the part worth testing, and they are: a box is always wide enough for its
longest word, a chain turns downward rather than being squeezed, a panel is never smaller than its
contents, a block already on the board never moves when the next one arrives, and panels never
overlap however badly the planner stacks them.

The routes are tested with **only the Anthropic SDK stubbed**, so zod validation, the NDJSON parser
and the SSE writer are the real code: a plan that is JSON but the wrong shape is a 502, a declined
topic is a 422 rather than a generic failure, and one unparseable line costs one block rather than
the whole drawing. The session hook is tested under jsdom with a teaching stream held open by hand,
so a turn can be superseded mid-sentence — the abandoned one must not draw and must not mark its
page taught.

## Not done yet

- **Mobile is usable, not comfortable.** Below `lg` the stream stacks under the board, at up to
  42% of the screen. That has been checked at 390px in a browser, but not on a handset, and a
  whiteboard you watch being drawn wants more room than a phone gives it.
- **Replay re-synthesises narration.** Everything Anthropic produced is stored and read back, so a
  replay makes **no** call to Anthropic — but the voice is generated again, at about $0.08 a lesson.
  Storing audio is a different problem and is not solved here.
- **The caps are monthly and coarse.** A per-user and a global dollar cap, plus a per-minute rate
  limit, all summed from `usage_event` — which is written _after_ a call returns, so a burst of
  simultaneous requests can overshoot by roughly one lesson. Fine for a cost backstop, not a DoS
  defence, and the code says so.
- **Learners are never emailed.** Resend's shared sender only delivers to the address the account was
  opened with, so the administrator can be written to and a learner cannot. `/pending` polls itself
  instead of promising a message that would never arrive.

## License

MIT
