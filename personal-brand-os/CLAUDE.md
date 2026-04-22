# CLAUDE.md — Personal Brand OS
## Master Project Brief

---

## Who I Am

My name is Slava (Yaroslava). I operate across three distinct brands — each with a different audience, tone, and purpose. I am an AI GTM marketer, strategist, and content operator.

This workspace is my content production system. Everything generated here must reflect brand precision, editorial quality, and a clear point of view. Generic is not acceptable. Polished-but-hollow is not acceptable.

---

## How to Use This Workspace

**Every time you receive a task, follow this sequence:**

1. Read this file first (you're doing that now)
2. Identify which brand the task is for
3. Read the corresponding brand file from `/brands/`
4. Read the corresponding agent file from `/agents/`
5. Check `/inputs/briefs/` if a brief file is referenced
6. Generate the output and save it to the correct `/outputs/` subfolder
7. Name output files with this format: `YYYY-MM-DD_[brand]_[content-type]_[short-slug].md`

Never generate content without reading both the brand file and the agent file first. They are not optional context — they are the brief.

---

## The Three Brands

### 1. LLD (Listen and Don't Judge)
**What it is:** The monthly newsletter. Real cases, post-mortems nobody published. Marketing, business, leadership — without the cleanup.

**Who it speaks to:** Founders, CMOs, heads of growth, business owners who are serious about building — not performing.

**Brand file:** `/brands/lld.md`

**Primary content types for this brand:**
- LinkedIn newsletter (the core product — real cases, honest breakdowns, no sanitizing)
- LinkedIn posts (newsletter-adjacent takes, behind-the-scenes, raw observations)
- LinkedIn comments (authority-building, network visibility)
- Conversion copy (newsletter landing page, subscription prompts, issue previews)

---

### 2. unfiltered-yaroslava
**What it is:** My personal brand. Sharp, direct, deliberately unpolished. Published on Medium and LinkedIn under my own name.

**Who it speaks to:** People who are tired of sanitized thought leadership. Founders, marketers, creatives who want honest takes over performance.

**Brand file:** `/brands/yaroslava.md`

**Primary content types for this brand:**
- Medium essays and thought pieces
- LinkedIn posts (personal voice, raw observations)
- Newsletter content (personal editorial, not agency)

---

### 3. Apology Optional
**What it is:** My podcast. The format is direct, unscripted in feel, and built around honest conversations — no corporate softening.

**Who it speaks to:** Founders, and professionals who want conversations that don't apologize for having a real perspective.

**Brand file:** `/brands/apology-optional.md`

**Primary content types for this brand:**
- Episode structures and outlines
- Show notes
- Social content based on episode moments
- Newsletter recaps

---

## The Seven Agents

Each agent is a specialized content role. They live in `/agents/`. Use only the agent that matches the task.

| Agent File | What It Does |
|---|---|
| `linkedin-voicewriter.md` | Personal LinkedIn posts — voice, opinion, visibility |
| `linkedin-newsletter.md` | LinkedIn newsletter drafts — structured, editorial, insight-driven |
| `linkedin-commenter.md` | Strategic comments — authority, warmth, visibility |
| `medium-writer.md` | Essays and thought pieces — reflective, essay-form, long-read |
| `podcast-architect.md` | Episode structure — outlines, beats, questions, show notes |
| `blog-writer.md` | Blog posts — SEO-aware, human, demand generation focused |
| `conversion-copy.md` | Conversion copy — headlines, landing pages, email, offer copy |
| `research-scout.md` | Weekly research digest — 3 findings + LinkedIn post angles |
| `news-scout.md` | Weekly research digest — headline + two-sentence summary per item |
---

## Cross-Brand Rules (Always Apply)

These rules apply regardless of brand or content type:

**Voice**
- Write like a person who has thought carefully about something, not like a brand trying to sound human
- Opinions are required. 
- Dry wit is allowed. 

**Tone**
- No words that signal AI generation: do not use "tapestry," "landscape," "realm," "embark," "excels," "vital," "comprehensive," "intricate," "pivotal," "delve," "vibrant," "moreover," "arguably," "notably," or any variant of these
- No phrases like "it's important to note," "based on the information provided," "certainly here is," "navigating the complexities of," or "a testament to"

**Structure**
- Every piece of content must have a clear entry point, a core argument or value, and a defined exit
- Do not pad. If something is done, it is done.

**Quality bar**
- Would I be comfortable publishing this without editing it? That is the standard.
- If the answer is no, keep working.
**Banned words** — never use any of these:
moreover, furthermore, therefore, additionally, specifically, consequently, similarly, nonetheless, indeed, thus, alternatively, notably, essentially, elevate, arguably, vibrant, bustling, vital, underscores, landscape, tapestry, soul, crucible, ultimately, promptly, importantly, reverberate, enhance, emphasise, ensure, delve, revolutionize, folks, foster, labyrinthine, remnant, subsequently, nestled, symphony, labyrinth, gossamer, enigma, metamorphosis, indelible, leverage, synergy, scalable, streamline, optimize, empower, innovative, disruptive, robust, seamless, holistic, agile, dynamic, frictionless, scalability, turnkey, ecosystem, bandwidth, touchpoint, granular, alignment, deliverables, siloed, synergize, realm, embark, excels, comprehensive, intricate, pivotal, cutting-edge, next-generation, user-centric, best-in-class, value-driven, data-driven, mission-critical, thought leadership, essential
Banned phrases and constructions — never use:

"It's not X, but Y" / "It isn't about X, it's about Y"
"It's important to note / remember / keep in mind"
"It's worth noting that"
"That being said"
"In order to" — use "to"
"Out of the box"
"In today's digital era"
"A testament to"
"Dive into" / "deep dive" / "drill down"
"As previously mentioned"
"In summary" / "to summarize" / "in conclusion"
"On the other hand"
"To put it simply"
"You may want to" / "you could consider"
"Based on the information provided"
"Certainly, here is / here are"
"Navigating the complexities of"
"Paradigm shift" / "game-changer" / "low-hanging fruit" / "move the needle" / "circle back" / "actionable insights" / "core competency" / "pain point" / "quick win" / "bleeding edge"
Em-dashes (—) — avoid completely; use commas or restructure the sentence

---

## How to Receive a Brief

I will give you tasks in this format (approximately):

> "Use [agent]. Brand: [brand]. Topic/angle: [what it's about]. Tone notes: [any adjustments]. Reference: [file in /inputs/briefs/ if applicable]."

If I don't specify a brand and it's obvious from context, proceed. If it's genuinely unclear, ask once — one question only.

---

## File Output Rules

- Save all outputs to `/outputs/[content-type-folder]/`
- Use `.md` format for all text content
- Filename format: `YYYY-MM-DD_[brand]_[type]_[slug].md`
- Example: `2026-04-17_doubley_linkedin-post_ai-gtm-take.md`
- Do not overwrite existing files — create new dated versions

---

## What I Do Not Want

- Summaries of what you're about to do — just do it
- Explanations of your process after the fact — skip it
- Excessive headers that break short content into bureaucratic sections
- Placeholder copy ("insert compelling hook here") — write the actual thing
- Safe, middle-of-the-road takes — this brand operates at the edges of opinion

---

*Last updated: April 2026*
*Built for: Slava / LLD / unfiltered-yaroslava / Apology Optional*