# 🩸 MiMoHorror

> **AI Horror Story Generator powered by Xiaomi MiMo V2.5**
> Describe your fear → get a personalized horror story set in your own environment

🔗 **Live demo:** [gyoomei.github.io/mimohorror](https://gyoomei.github.io/mimohorror/) · 📂 **Repo:** [github.com/gyoomei/mimohorror](https://github.com/gyoomei/mimohorror)

---

## What it does

MiMoHorror writes deeply personal horror stories based on YOUR specific fears. Describe what scares you — dark basements, mirrors, being watched, abandoned places — and the AI crafts an immersive second-person horror story set in your environment with sensory details, atmospheric sounds, and an unsettling ending.

```
You type:     "Being watched. My apartment in Jakarta. Strange noises at 3am."

MiMo writes:  A slow-burn psychological horror where you notice your
              reflection in the mirror moves 0.5 seconds too late.
              SCRATCH. SCRATCH. The sound comes from inside the walls.
              You live on the 12th floor. There is no attic.

              ---SCENE---

              The mirror fogs from the inside. A handprint appears.
              It's your hand size. It's your ring.

              [ASCII art of a cracked mirror]
```

---

## Features

- 🩸 **6 Horror Genres** — Psychological, Supernatural, Cosmic, Folk, Slasher, Found Footage
- 🎭 **Personalized Stories** — Based on YOUR fear, location, and personal details
- 📝 **Second Person POV** — "You" perspective for maximum immersion
- 🎨 **ASCII Art** — Horror-themed ASCII illustrations per story
- 💀 **Scene Breaks** — Gradual tension building with visual breaks
- 📖 **Story Collection** — Save favorites to localStorage (up to 30 stories)
- 📋 **Copy & Share** — Copy story text to clipboard
- 🔄 **Regenerate** — Don't like it? Regenerate with same inputs
- 🌗 **Dark/Light Mode** — Dark by default (as horror should be)
- 🔤 **Creepster Font** — Horror display font + Nunito body + JetBrains Mono for ASCII
- 🌫️ **Atmospheric Effects** — Flicker glow overlay + fog drift particles
- 📱 **Mobile Responsive** — Fluid layout from 375px to 1920px
- 🔁 **Retry Logic** — 3-attempt fetch with graceful fallback

---

## How it works

```
┌─────────────────────────────────────────────────────────┐
│  Input: Fear + Location + Details + Genre               │
│                          ↓                               │
│  MiMo V2.5 (Pollinations.ai)  →  Personalized story     │
│                          ↓                               │
│  Story Parser              →  Title + body + ASCII art   │
│                          ↓                               │
│  Markdown Renderer         →  Bold, italic, scene breaks │
│                          ↓                               │
│  Collection (localStorage) →  Save & revisit stories     │
└─────────────────────────────────────────────────────────┘
```

**Zero backend.** Everything runs client-side. No API key. No tracking.

---

## The 6 Horror Genres

| Genre | Description |
|---|---|
| 🧠 **Psychological** | Slow-burn dread, unreliable narrator, paranoia, questioning reality |
| 👻 **Supernatural** | Ghosts, demons, curses, haunted places, escalating manifestations |
| 🌌 **Cosmic** | Lovecraftian incomprehensible entities, existential dread |
| 🏚️ **Folk** | Rural folklore, ancient rituals, isolated communities |
| 🔪 **Slasher** | Relentless pursuer, survival horror, chase sequences |
| 📹 **Found Footage** | Discovered documents, audio transcripts, video logs |

---

## Stack

- **Frontend:** Vanilla JavaScript, single HTML file (~25KB total)
- **AI:** [Xiaomi MiMo V2.5](https://github.com/XiaomiMiMo) via [Pollinations.ai](https://text.pollinations.ai/) — free, no API key
- **Fonts:** [Creepster](https://fonts.google.com/specimen/Creepster) + [Nunito](https://fonts.google.com/specimen/Nunito) + [JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono)
- **Storage:** localStorage for story collection
- **Hosting:** GitHub Pages (zero infra cost)

---

## Run locally

```bash
git clone https://github.com/gyoomei/mimohorror.git
cd mimohorror
python3 -m http.server 8080
# open http://localhost:8080
```

---

## License

MIT — fork it, haunt your friends.

---

**Built with 🧠 [Xiaomi MiMo V2.5](https://github.com/XiaomiMiMo) · Submitted to the [Xiaomi MiMo 100T program](https://100t.xiaomimimo.com/)**
