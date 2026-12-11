<p align="center">
  <a href="https://dev-tube-eight.vercel.app">
    <img src="docs/readme/hero.webp" alt="Cubicle: the word Cubicle and the line The AI and ML videos worth your time, in one syllabus, next to a screenshot of the home page with topic chips and a grid of lecture videos." width="100%">
  </a>
</p>

<h1 align="center">Cubicle</h1>

<p align="center">
  <b>The AI and ML videos worth your time, in one syllabus.</b><br>
  <a href="https://dev-tube-eight.vercel.app"><b>Open Cubicle →</b></a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#how-it-works">How it works</a> ·
  <a href="#limits">Limits</a>
</p>

<p align="center">
  <img alt="React + Vite" src="https://img.shields.io/badge/React_+_Vite-b7e4c7?style=flat-square&labelColor=1e4d3a">
  <img alt="Python pipeline" src="https://img.shields.io/badge/pipeline-Python_+_DuckDB-b7e4c7?style=flat-square&labelColor=1e4d3a">
  <img alt="No login" src="https://img.shields.io/badge/no_login-no_tracking-b7e4c7?style=flat-square&labelColor=1e4d3a">
  <a href="LICENSE"><img alt="MIT" src="https://img.shields.io/badge/license-MIT-8a8f98?style=flat-square"></a>
</p>

<!-- product-summary:start -->
Cubicle is a free, login-free catalogue of YouTube videos for machine learning, AI engineering, programming, DSA, system design and interview prep, laid out as a syllabus of **12** sections and about **100** topics. A video is listed only when more than one independent source vouches for it: Hacker News commenters, university course pages, GitHub roadmaps and a short list of trusted channels. On top sit study tools (notes, spaced review, a daily plan, focus mode and an optional AI study guide), and your progress stays in your own browser.
<!-- product-summary:end -->

![Cubicle: the home page with topic chips, a Today card for building a study plan, a 6,647-video catalogue banner and a grid of lecture videos.](docs/readme/screenshot-main.webp)

## What it does

| Feature | What you get |
| --- | --- |
| **Syllabus** | **12** sections and about **100** topics, from Python to LLM internals to MLOps. |
| **Why it is here** | Each video shows how many Hacker News users and course lists recommended it. |
| **Freshness** | A freshness bar on every video, and a "May be outdated" tag on old tool-specific tutorials. |
| **Library** | Liked, Watch later and Done, with a progress page and undo. |
| **Study tools** | Timestamped notes, spaced review at **3, 7, 30 and 90** days, a daily plan with 15, 30 or 60 minute budgets, focus mode and a 25/5 timer that counts only while a video plays. |
| **Explore** | What is happening in AI right now, from Hacker News, lab blogs, papers and new repos. |
| **Ask AI** | A study guide that searches the catalogue, builds a plan and quizzes you. |
| **Shortcuts** | `j` / `k` move, `w` save, `d` done, `/` search, `n` note, Ctrl or Cmd + K command palette. |
| **Themes** | Light and dark, responsive down to phones, installable as an app. |

## Screens

<table>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-syllabus.webp" alt="Syllabus: sections such as Programming and CS Foundations expanded into topics with video counts."></td>
    <td width="50%"><img src="docs/readme/screenshot-watch.webp" alt="Watch page: an embedded lecture with notes, recommendation sources and an Up next queue."></td>
  </tr>
  <tr>
    <td width="50%"><img src="docs/readme/screenshot-plan.webp" alt="Study plan: pick a goal and a time per day, then plan with AI."></td>
    <td width="50%"><img src="docs/readme/screenshot-skills.webp" alt="Skills and weekly report: study time this week and syllabus coverage per topic."></td>
  </tr>
</table>

## Run locally

Needs Node.js 18 or newer. No keys are required to run the site.

```bash
git clone https://github.com/dhrma-tech/Cubicle.git
cd Cubicle/site
npm install
npm run dev
```

Then open http://localhost:5173.

Ask AI needs a provider key. Without one, visitors can paste their own free Gemini key in the Ask AI panel. Keys are set as Vercel environment variables, never in the browser or the repo:

| Variable | Purpose | Default |
| --- | --- | --- |
| `GEMINI_API_KEY` | Google Gemini | `gemini-3.6-flash`, then `gemini-3.5-flash-lite` |
| `GROQ_API_KEY` | Groq | `llama-3.3-70b-versatile` |
| `ANTHROPIC_API_KEY` | Anthropic Claude | `claude-haiku-5-5` |
| `OPENAI_API_KEY` | OpenAI or any compatible host via `OPENAI_BASE_URL` | `gpt-4.1-mini` |
| `AI_PROVIDERS` | Provider order | `gemini,groq,anthropic,openai` |
| `AI_DAILY_LIMIT` | Requests per visitor per day | `40` |
| `AI_GLOBAL_DAILY_LIMIT` | Requests per day across all visitors | `3000` |
| `ALLOWED_ORIGINS` | Extra origins allowed to call the proxy, comma separated. Your own host is always allowed | empty |
| `AI_DEBUG` | Set to `1` to return upstream error details | off |
| `GEMINI_MODEL`, `GROQ_MODEL`, `ANTHROPIC_MODEL`, `OPENAI_MODEL` | Override models | |

Providers are tried in order; if one is busy, rate limited or rejects its key, the next one answers. One key is enough. Also set a monthly spend cap in each provider's dashboard: the in-code rate limits are per serverless instance and best effort, so the provider cap is your real ceiling.

<details>
<summary>All commands</summary>

| Command | What it does |
| --- | --- |
| `npm run dev` | Start the local site (from `site/`) |
| `npm run build` | Type-check and build the static site to `site/dist` |
| `npm run preview` | Serve the built site locally |
| `python run_all.py` | Run the whole pipeline without keys (from `pipeline/`) |
| `python run_all.py --api --skip-hn` | Run with the YouTube API, reusing cached Hacker News data |
| `python run_all.py --api --llm --skip-hn` | Also run the optional Claude Haiku labeling pass |

</details>

## How it works

The catalogue is built offline by the Python pipeline in [`pipeline/`](pipeline) and shipped as JSON to the static site in [`site/`](site).

1. **Collect.** Read the public Hacker News archive and extract every YouTube link from comments, plus GitHub awesome-lists, university syllabus pages and a list of trusted channels.
2. **Check.** Check each video through YouTube oEmbed so deleted or blocked videos are dropped. With an API key, also get duration, publish date, description and tags.
3. **Gate.** A video becomes a candidate only with a recommending comment, a listing in a curated source, or a trusted channel.
4. **Classify.** Rules (and optionally Claude Haiku) place each video in one syllabus topic with a level: beginner, intermediate or advanced.
5. **Score.** Score = vouch signal × (0.5 + 0.5 × freshness). The vouch signal counts distinct Hacker News users, recommending comments, course lists and channel trust.
6. **Freshness.** Freshness = 0.5 ^ (age ÷ half-life), with a half-life of 10 years for evergreen topics, 3 for semi-fresh and 1 for fast-moving ones. A non-evergreen video below 0.4 is tagged "May be outdated".
7. **Export.** Up to 150 videos per topic go to JSON for the site, plus a downloadable data zip with a `DATA.md` file.

| Layer | Tech |
| --- | --- |
| Site | Vite, React 18, TypeScript (strict), plain CSS, hash routing |
| State | Browser localStorage (key `devtube.study.v1`), no accounts |
| API | Three Vercel serverless functions in `site/api` (`chat`, `news`, `video`) |
| Fonts | Bricolage Grotesque and Instrument Sans, bundled locally |
| Pipeline | Python, DuckDB over the Hugging Face `open-index/hacker-news` Parquet files, YouTube oEmbed and Data API v3 |
| Videos | Embedded with `youtube-nocookie.com` |

<details>
<summary>Study tools and where to find them</summary>

Everything below is local to the browser. Use Settings, Export progress to move it between devices.

| Feature | Where |
| --- | --- |
| Today card, time budget chips (15, 30, 60 min), study plan from a track or section, or built by Ask AI (`save_plan`) | Home, `#/plan` |
| Timestamped notes (press `n` to stamp), click to seek, Markdown export | Watch page |
| Resume position, remembered playback speed, Up next queue with auto-next and "fit to N minutes" | Watch page, `#/queue` |
| Spaced review at 3, 7, 30, 90 days for Done videos and Shorts "Got it", with "Quiz me with AI" | `#/review` |
| Focus mode and a 25/5 Pomodoro timer | Watch page |
| Skill map (syllabus coverage and gaps) and weekly report | `#/skills` |
| Follow channels and topics, "New for you" feed | `#/following` |
| Command palette (Ctrl or Cmd + K) | Everywhere |
| Installable app and share target: share a YouTube link to Cubicle and Ask AI proposes it | Browser install prompt |

</details>

<details>
<summary>Rebuild the catalogue</summary>

Python 3.10 or newer. The pipeline works without any key, but a free YouTube key adds durations, publish dates and whole channels and playlists, which makes the catalogue much larger.

```bash
cd pipeline
pip install -r requirements.txt
python run_all.py                         # no key, smaller result

# YouTube Data API v3 key: Google Cloud Console > APIs and Services > Library,
# then Credentials > API key, restricted to that API
export YT_API_KEY="your-key"              # Windows PowerShell: $env:YT_API_KEY="your-key"
python run_all.py --api --skip-hn

export ANTHROPIC_API_KEY="your-key"       # optional label cleanup
python run_all.py --api --llm --skip-hn

cd ../site && npm run build               # static site in site/dist
```

</details>

<details>
<summary>Explore: sources for what is happening in AI</summary>

The Explore page is built from free sources, with no keys:

| Source | What it adds |
| --- | --- |
| Hacker News (Algolia API) | AI stories from the last 3 days, ranked by points and comments |
| Lab blogs and newsletters | OpenAI, Anthropic, Google DeepMind, Google AI, Google Research, Microsoft Research, NVIDIA, Hugging Face, Simon Willison, Import AI, Latent Space |
| Hugging Face daily papers | Most upvoted new papers |
| GitHub search | New AI repos created this week, ranked by stars |
| Lobsters | AI and ML tags |

`pipeline/07_fetch_news.py` writes `site/public/data/news.json`. Run it to refresh, then commit the file to redeploy. To refresh every 2 hours, move `docs/news-workflow.yml` to `.github/workflows/news.yml`. Reddit blocks automated access, so it is tried but usually skipped.

</details>

<details>
<summary>Folder structure</summary>

```text
Cubicle/
├── pipeline/            Python data pipeline
│   ├── 01_extract_hn.py       read Hacker News archive, extract YouTube links
│   ├── 02_extract_sources.py  read GitHub lists, syllabi, channels
│   ├── 03_merge.py            combine signals, apply candidate gate
│   ├── 04a_oembed.py          availability, title, channel (no key)
│   ├── 04b_youtube_api.py     duration, dates, channel and playlist expansion
│   ├── 05_classify.py         rule based topic and level
│   ├── 05b_llm_label.py       optional Claude Haiku labels
│   ├── 06_score_export.py     scoring, freshness, JSON and data zip
│   ├── 07_fetch_news.py       Explore page news (free sources)
│   ├── build_taxonomy.py      generates the syllabus
│   └── run_all.py             runs everything in order
├── site/                Vite + React site and API
├── data/                seeds.json (channels, syllabi, lists), taxonomy.json (generated)
├── docs/                plan, screenshots
├── SECURITY.md
└── README.md
```

</details>

## Deploy

1. Import the repo in Vercel and set **Root Directory** to `site`.
2. Build command `npm run build`, output directory `dist` (the defaults).
3. Add the environment variables above under Settings, Environment Variables, then redeploy.

Security headers and a Content Security Policy are set in `site/vercel.json`. If you add a new third-party origin (analytics, fonts, another API), add it to the policy or the browser will block it. The pipeline uses separate variables: `YT_API_KEY` (restrict it to the YouTube Data API in Google Cloud) and `ANTHROPIC_API_KEY` for the optional labeling pass. Never commit a key; `.env` files are git-ignored.

## Privacy and security

- No accounts, no analytics, no cookies set by Cubicle.
- Likes, notes, history, plans and progress stay in your browser (localStorage).
- Ask AI sends your message and a short slice of catalogue context to the AI provider through the proxy, or straight to Google if you use your own key. Do not type anything private into it.
- A key you paste into the panel is stored in your browser only; clear it in Settings.
- YouTube sees embed requests (served via `youtube-nocookie.com`).
- Settings, Erase everything clears all local data.
- Threat model, protections and how to report a problem: [SECURITY.md](SECURITY.md). In short: no secrets in the repo, an origin-checked and rate-limited AI proxy, strict CSP and security headers, validated inputs, http(s)-only links, and no server-side user data.

## Limits

- Without a YouTube API key, rebuilt data has no durations or exact publish dates.
- Topic labels come from keyword rules unless you run the LLM pass, so some videos are misfiled.
- Hacker News leans toward programmers, so math for ML and research papers are thinner.
- A recommendation is a signal, not proof a video is good.
- No automated test suite yet; the site was checked with browser tests during development.
- Videos can be deleted or blocked on YouTube later, so refresh the data from time to time.

Issues and pull requests are welcome, especially new trusted channels, syllabus sources and better topic keywords. Keep changes small and describe the source or rule you changed. Report security problems privately, as described in [SECURITY.md](SECURITY.md).

## Credits

- Inspired by Andrej Karpathy's [HackerTube](https://hackertube.org). Cubicle narrows the idea to one audience and adds a learning order, freshness scoring and a study layer.
- Hacker News data: [`open-index/hacker-news`](https://huggingface.co/datasets/open-index/hacker-news) on Hugging Face, under ODC-By 1.0.
- Video titles, thumbnails and channel names belong to their owners and are shown through YouTube.

Built by **Dharmaraj Aparadh** ([@dhrma-tech](https://github.com/dhrma-tech)).

## License

MIT. See [LICENSE](LICENSE).
