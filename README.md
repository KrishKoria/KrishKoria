<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./assets/banner-dark.svg">
  <img alt="Krish Koria, software engineer in India. I build agents, web apps, audio models and data pipelines." src="./assets/banner-light.svg" width="100%">
</picture>

**[krishkoria.com](https://www.krishkoria.com)** · [LinkedIn](https://www.linkedin.com/in/krishkoria) · [Email](mailto:krishkoria2004@gmail.com) · [Book a call](https://cal.com/krishkoria)

Hi, I'm Krish. I like working out why something breaks, then fixing it so it stays fixed. That habit has taken me through a Discord client in Rust, a WhatsApp platform in Go, and a pipeline that checks whether an AI agent's answers are right.

I finished my B.Tech at IIIT Pune in 2026 and spent most of that year as an AI engineer at Abacus Insights. I'm looking for my next team, in India or remote.

## How I work

- **I find the cause before I change the code.** Some WhatsApp templates showed as pending after Meta had already rejected them. Meta's reply included the real status, and the app never read it. [My fix](https://github.com/shridarpatil/whatomate/pull/668) reads it.
- **I start with a failing test.** If I haven't seen it fail on the old code, I can't say my change fixed anything.
- **I measure, then decide.** My webhook service accepted 6,796 of 18,000 events in a load test. I changed how it writes to SQLite and ran the same test again. [It accepted all 18,000](https://github.com/KrishKoria/Webhook-Delivery-Service/pull/5).
- **I stay until review is done.** [One upload fix](https://github.com/ViceVerse-cz/Serein/pull/1551) took six commits, because reviewers found cases I had missed.
- **I write down my decisions.** [My pull requests](https://github.com/ViceVerse-cz/Serein/pull/1615) say what I chose, why, and what I left alone, so the next person doesn't have to guess.

## Open source

I started with one test for pandas. Most of my fixes since then are in Serein, because it's the Discord client I use.

| Project | What I did | Merged |
| :-- | :-- | :-- |
| **[Serein](https://github.com/ViceVerse-cz/Serein)**<br>Native Discord client, Rust | [Poll voter lists](https://github.com/ViceVerse-cz/Serein/pull/1601), [timed Do Not Disturb](https://github.com/ViceVerse-cz/Serein/pull/1439), [animated AVIF](https://github.com/ViceVerse-cz/Serein/pull/1509), and [uploads that survive a channel switch](https://github.com/ViceVerse-cz/Serein/pull/1551) | [![Merged PRs in Serein](https://img.shields.io/github/issues-search?query=repo%3AViceVerse-cz%2FSerein%20author%3AKrishKoria%20is%3Apr%20is%3Amerged&label=PRs&style=flat-square&color=2f6b52)](https://github.com/ViceVerse-cz/Serein/pulls?q=is%3Apr+is%3Amerged+author%3AKrishKoria) |
| **[whatomate](https://github.com/shridarpatil/whatomate)**<br>WhatsApp Business platform, Go and Vue | [Stored the template status Meta returns](https://github.com/shridarpatil/whatomate/pull/668) and [kept ad referrals on incoming messages](https://github.com/shridarpatil/whatomate/pull/669) | [![Merged PRs in whatomate](https://img.shields.io/github/issues-search?query=repo%3Ashridarpatil%2Fwhatomate%20author%3AKrishKoria%20is%3Apr%20is%3Amerged&label=PRs&style=flat-square&color=2f6b52)](https://github.com/shridarpatil/whatomate/pulls?q=is%3Apr+is%3Amerged+author%3AKrishKoria) |
| **[pandas](https://github.com/pandas-dev/pandas)**<br>Data analysis, Python | [Regression test for `value_counts` with `pd.NA`](https://github.com/pandas-dev/pandas/pull/72158) | [![Merged PRs in pandas](https://img.shields.io/github/issues-search?query=repo%3Apandas-dev%2Fpandas%20author%3AKrishKoria%20is%3Apr%20is%3Amerged&label=PRs&style=flat-square&color=2f6b52)](https://github.com/pandas-dev/pandas/pulls?q=is%3Apr+is%3Amerged+author%3AKrishKoria) |

## Things I've built

- **[AutoWeave](https://github.com/KrishKoria/AutoWeave)** is a drag-and-drop workflow builder with AI steps, webhook triggers and live run status. [Try it](https://auto-weave.vercel.app/) or read the [case study](https://www.krishkoria.com/work/autoweave).
- **[HarmonyAI](https://github.com/KrishKoria/HarmonyAI)** turns text into music, with ACE-Step, Qwen2-7B and SDXL-Turbo on serverless GPUs. [Try it](https://harmony-ai-ten.vercel.app/) or read the [case study](https://www.krishkoria.com/work/harmonyai).
- **[Meet.AI](https://github.com/KrishKoria/Meet.AI)** puts an AI agent in your video call, then gives you a summary and a transcript you can question. [Try it](https://meet-ai-three-alpha.vercel.app/) or read the [case study](https://www.krishkoria.com/work/meet-ai).
- **[Axiom](https://github.com/KrishKoria/Axiom)** is a browser IDE where you code with Claude, with live preview, a terminal and GitHub sync. [Try it](https://axiom-green-alpha.vercel.app).
- **[What's This Sound?](https://github.com/KrishKoria/WhatsThisSound)** classifies audio with a CNN I trained, and shows you what each layer saw. [Try it](https://whats-this-sound.vercel.app/).
- **[Webhook Delivery Service](https://github.com/KrishKoria/Webhook-Delivery-Service)** is a Go service that checks HMAC signatures and retries failed deliveries with backoff. [Try it](https://webhook-delivery-110005729669.us-central1.run.app).
- **[Metroidvania](https://github.com/KrishKoria/Metroidvania)** is a Godot 4 platformer I make for fun.

## Where I've worked

**AI Engineer, [Abacus Insights](https://www.abacusinsights.com)**, Feb to Oct 2026. I built the pipeline that scores an NL2SQL agent over 1,000+ questions for about $0.30 per 100, and a CLI that promotes agent configs across 10 environments in seconds instead of hours. As an intern I built RxNorm ingestion on Databricks.

**Software Engineering Intern, [Dobr.AI](https://dobr.ai)**, Aug to Oct 2025. I built live interview recording with WebRTC and chunked S3 uploads, so a dropped connection kept the partial recording.

At IIIT Pune I was Technical Head of the robotics club, where I led 20+ members and helped run workshops for 100+ students. I was also 2nd runner-up at Odoo Hackathon 2025, out of 19,000+ participants.

I work in Python, TypeScript and Go, mostly with FastAPI, Next.js, PostgreSQL, PyTorch, Databricks, Docker and AWS. I'm also contributing in Rust.

If you're hiring, or you have a bug nobody can explain, [email me](mailto:krishkoria2004@gmail.com) or [book a call](https://cal.com/krishkoria).
