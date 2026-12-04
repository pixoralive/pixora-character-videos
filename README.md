<p align="center">
  <img src="assets/banner.png" alt="Pixora character videos" width="100%">
</p>

<p align="center">
  <a href="LICENSE"><img alt="License: MIT" src="https://img.shields.io/badge/license-MIT-ff2fd9?style=flat-square"></a>
  <img alt="Platform: YouTube Shorts" src="https://img.shields.io/badge/platform-YouTube%20Shorts-111111?style=flat-square&logo=youtube&logoColor=white">
  <img alt="Built with Python" src="https://img.shields.io/badge/built%20with-Python-111111?style=flat-square&logo=python&logoColor=white">
  <img alt="Docs only" src="https://img.shields.io/badge/content-docs%20only-111111?style=flat-square">
</p>

<h1>
  <img src="assets/logo.png" alt="Pixora robot" width="64" align="left">
  &nbsp;Pixora Character Videos
</h1>

How the Pixora character videos are made, from research to publish. Everything is built locally with open tools and a custom Python animation engine.

Channel: https://youtube.com/@pixoralive1

This repository holds documents only: process notes, rules and templates. It has no source code, credentials, scripts or account details.

## What the videos are

- Short character stories with a split-screen structure: two contrasting voices answer each other line by line.
- One child shown at three ages, so the same moment changes meaning as the child grows.
- Short lines, a repeating phrase that carries the story, and a loop that restarts the video after the last frame.

## Pipeline

<p align="center">
  <img src="assets/pipeline.png" alt="Pipeline: research, script, timeline, voices, animation, render and QA, blind review, cover and publish, feedback loop, metrics" width="100%">
</p>

| Stage | What happens | Document |
| --- | --- | --- |
| 0. Research | Audience and topic choice, title options | [00-research-and-topic.md](docs/00-research-and-topic.md) |
| 1. Script | Split screen, three ages, short lines | [01-script.md](docs/01-script.md) |
| 2. Timeline | The story as data, with automatic checks | [02-timeline-as-data.md](docs/02-timeline-as-data.md) |
| 3. Voices and sound | Voice identity, speech checks, loudness | [03-voices-and-sound.md](docs/03-voices-and-sound.md) |
| 4. Animation | Custom Python engine, lit rooms, jointed characters | [04-direction-and-animation.md](docs/04-direction-and-animation.md) |
| 5. Render and QA | Parallel render and automated checks | [05-render-and-qa.md](docs/05-render-and-qa.md) |
| 6. Blind review | A reader who does not know the story | [06-blind-reader-review.md](docs/06-blind-reader-review.md) |
| 7. Cover and publish | Cover, title, description, pinned comment | [07-cover-and-publish.md](docs/07-cover-and-publish.md) |
| 8. Feedback loop | Versioned renders, rules that stick | [08-feedback-loop.md](docs/08-feedback-loop.md) |
| 9. Metrics | Measure after publishing | [09-metrics.md](docs/09-metrics.md) |

Templates: [episode brief](docs/templates/episode-brief.md), [QA checklist](docs/templates/qa-checklist.md).

## Principles

- **The story is data.** Every line has a time, a speaker and a panel, and machines check it before a human watches.
- **Each character has one voice identity** that stays the same across episodes.
- **One engine, built in layers**, with a layer per episode.
- **Automated QA first, human review second.** A reader who has never seen the story reviews it before it is sent.
- **Every note becomes a new version**, and every lesson becomes a rule.

## Quality gates

- Final mix at -14 LUFS with a -2 dB peak.
- No silent ending: the video loops back to the first frame.
- Speech is checked with a speech-recognition model, line by line.
- Text sizes, safe areas, still moments and joint angles are checked on every render.

## Roadmap

- [ ] Add a short glossary of terms.
- [ ] Keep updating the rules as new lessons come in.

## License

MIT. See [LICENSE](LICENSE).

---

<p align="center">Maintained by the <b>Pixora</b> team · <a href="mailto:hello@pixoralive.live">hello@pixoralive.live</a></p>
