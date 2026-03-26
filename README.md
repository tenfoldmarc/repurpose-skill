# Repurpose Skill
### A Claude Code Skill by [@tenfoldmarc](https://www.instagram.com/tenfoldmarc)

See a reel with a fire hook? Don't start from scratch. Drop the link, and Claude downloads it, transcribes it, keeps the hook that stopped the scroll, and rewrites the rest in your voice. Ready-to-record script in under a minute.

---

## What It Does

1. You type `/repurpose` + an Instagram reel URL
2. Claude asks: adapt to your voice, or a new angle?
3. Downloads and transcribes the reel automatically
4. Keeps the original hook verbatim (that's what worked)
5. Rewrites the body in your voice or toward your angle
6. Delivers a ready-to-record script under 100 words
7. Offers to save the hook to your personal hooks database

---

## Requirements

- A Mac or Linux computer
- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) installed and working
- Python 3 (pre-installed on Mac)
- yt-dlp — `pip3 install yt-dlp`
- ffmpeg — `brew install ffmpeg` (Mac) or `sudo apt install ffmpeg` (Linux)
- Whisper — `pip3 install openai-whisper`

Don't worry about checking these manually — the skill verifies everything on first run and tells you exactly what to install if anything's missing.

---

## Install

### Step 1 — Open your terminal

**Mac:** Press `Command + Space`, type **Terminal**, hit Enter.
**Linux:** Open your terminal app.

### Step 2 — Run this command

```bash
git clone https://github.com/tenfoldmarc/repurpose-skill ~/.claude/skills/repurpose
```

### Step 3 — Open Claude Code

```bash
claude
```

### Step 4 — Run the skill

```
/repurpose https://www.instagram.com/reel/YOUR_REEL_URL/
```

First run asks about your voice style and default CTA. Takes about 2 minutes.

---

## Usage

**Repurpose in your voice:**
```
/repurpose https://www.instagram.com/reel/DVZrETBDQSw/
> my voice
```

**Repurpose with a specific angle:**
```
/repurpose https://www.instagram.com/reel/DVZrETBDQSw/
> Rewrite for real estate agents who are skeptical about AI
```

---

## Updating

```bash
cd ~/.claude/skills/repurpose && git pull
```

---

## Built By

[@tenfoldmarc](https://www.instagram.com/tenfoldmarc) — Follow for daily AI automation walkthroughs. Real systems, not theory.
