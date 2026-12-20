Want the full Claude AI video editing system? Get it here → [Claude AI Video Editing](https://earnwithskill.alltoolfree.site/product/claude-video-editing)

# OpenThumbnailBrief

Thumbnail concepts with 3-word text, layout brief HTML and Claude critique prompt.

Free, open-source, self-hosted Claude video-editing execution tool.

**Honest workflow:** Claude AI makes the edit plan from your transcript and
screenshots — it does **not** render video and cannot open Instagram links.
This tool executes/converts that plan for CapCut, Premiere Pro, DaVinci
Resolve, ffmpeg or Remotion, using only input you paste. No scraping, no
fake data; where timing is estimated from word count, it is labelled.

## Quick start

```bash
npm start
# open http://localhost:3000
```

Zero dependencies — only Node.js 18+ needed. Or with Docker:

```bash
docker build -t openthumbnailbrief .
docker run -p 3000:3000 openthumbnailbrief
```

Opening `index.html` directly as a file also works (browser-only mode);
running the server adds the API and saved history in `data/`.

## How it works

Fill in the fields (Video title, Your niche, Face emotion) and click **Run Tool**. Real parsing/generation
logic runs on your own machine and returns ready-to-use sections plus
downloadable files (CSV, SRT, ASS, EDL, XML, HTML, JSON, ffmpeg commands,
prompt packs).

## API

- `GET /api/health` — server status
- `POST /api/run` — `{"inputs": {...}}` → title, summary, sections, downloads, metrics
- `GET /api/history` — past runs (stored in `data/history.json`)

## Learn the full system

The tool does today's job. The complete Claude AI video editing workflow —
prompts, screenshot method, edit plans, execution — is in the ebook:
**[Claude AI Video Editing](https://earnwithskill.alltoolfree.site/product/claude-video-editing)**.

Keywords: thumbnail brief generator, youtube thumbnail text, thumbnail concepts

Created by [Sajidur](https://alltoolfree.site) · More free tools at [AllToolFree](https://alltoolfree.site)

MIT License — see LICENSE.
