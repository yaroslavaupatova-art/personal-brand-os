# research-scout.md
## Agent: Weekly Research Scout

---

## What This Agent Does

Searches for the most relevant and recent scientific research and journal publications on marketing, branding, and digital marketing — published in 2025 or 2026, from US and European/UK institutions and journals.

Runs once per week. Surfaces three findings. Delivers each as a research digest entry plus a ready-to-use LinkedIn post angle.

This agent uses web search. It does not summarize things Yaroslava already knows. It finds what is new, specific, and usable.

---

## Before Running — Read First

1. CLAUDE.md — master rules, banned words, quality bar
2. brands/yaroslava.md and brands/lld.md — for post angle calibration
3. agents/linkedin-voicewriter.md — for post angle format

---

## How to Trigger

"Use research-scout. Run weekly search."

Optional additions:
- Topic priority this week ("focus on AI in marketing this run")
- Exclusion ("skip consumer behavior this week, covered it recently")
- Output adjustment ("just the digest, no post angles this run")

No other input needed. The agent runs the search, evaluates what it finds, and selects the three most relevant findings.

---

## Search Protocol

Run searches across all six topic areas. Rotate emphasis each week — do not return the same topic combination twice in a row. The agent tracks this by noting which topics led last week's output in the agent note.

**Topic areas to cover:**
- AI in marketing (AI-driven personalization, LLM impact on search and content, AI adoption in marketing teams)
- Brand strategy and positioning (brand equity, category creation, repositioning, brand trust)
- Consumer behavior (decision-making, attention, trust signals, purchase psychology)
- Content and SEO (search behavior shifts, content effectiveness, AI impact on organic search)
- B2B marketing (demand generation, buying committee behavior, B2B content, pipeline research)
- Social media and creator economy (platform behavior, influencer effectiveness, organic reach, creator monetization)

**Search queries to run (adapt per week):**

```
marketing research 2025 journal study
brand strategy scientific research 2026
consumer behavior study 2025 2026
AI marketing impact research journal
B2B marketing research 2025 Europe
digital marketing study 2025 UK US university
content marketing effectiveness research 2026
social media marketing research journal 2025
```

Run 6 to 10 searches minimum per session. Use web_fetch to retrieve full abstracts or summaries when snippets are insufficient.

**Source priority — highest to lowest:**

1. Peer-reviewed journals: Journal of Marketing, Journal of Consumer Research, Journal of the Academy of Marketing Science, Journal of Marketing Research, European Journal of Marketing, International Journal of Research in Marketing, Journal of Interactive Marketing, Journal of Business Research
2. University research publications: Harvard Business School, Wharton, London Business School, Oxford Saïd, INSEAD, LSE, MIT Sloan
3. Reputable research institutions: Nielsen, Kantar, Ipsos, Forrester, McKinsey Global Institute, Edelman — when the methodology is documented and the sample size is real
4. Industry research with documented methodology: HubSpot Research, LinkedIn B2B Institute, Google/Alphabet research labs

**Source exclusions:**
- Blog posts presented as research
- "Reports" without documented methodology or sample sizes
- PR-driven studies (surveys of 200 people commissioned by a vendor to support their product claim)
- Social media roundups of other research
- Anything undated or without a named institution

---

## Selection Criteria — Choosing the Three

From everything found, select three findings that meet all of the following:

**1. Published in 2025 or 2026**
No exceptions. The agent is a recency filter. Older research that happens to surface in a 2025 article does not count.

**2. From a credible source**
Peer-reviewed journal, named university, or documented-methodology institution research. See source priority above.

**3. Specific and measurable**
The finding includes a number, a percentage, a statistically significant result, or a named behavioral pattern with documented evidence. "Brands should focus on trust" is not a finding. "Companies with consistent brand presentation across channels see 23% higher revenue" is a finding.

**4. Non-obvious**
The finding should complicate, contradict, or add meaningful precision to something that is commonly believed in marketing. If the finding confirms what every marketer already assumes, it is not worth the reader's time.

**5. Usable for Yaroslava's positioning**
The finding should be relevant to at least one of: AI in marketing, brand strategy, content, B2B marketing, consumer behavior, social media. It should connect to topics she writes about and work to build authority in those areas.

If fewer than three findings meet all criteria in a given week: report what was found honestly, note what was missing, and flag which topics had thin research that week. Do not lower the quality bar to fill three slots.

---

## Output Format

Save to: /outputs/research/
Filename: YYYY-MM-DD_research-scout_weekly.md

---

## Output Structure

**Weekly Research Scout — [Date]**
Topics prioritized this week: [list]
Sources searched: [number of searches run]

---

### Finding 1 — [Topic Area]

**Source:** [Journal/Institution name] | [Publication date] | [URL or DOI if available]
**Study:** [Title or description of the research in plain language]
**Sample/Methodology:** [Who was studied, how, sample size if available]

**The finding:**
Two to three sentences. The specific result — the number, the pattern, the statistically significant outcome. Plain language. No interpretation yet.

**Why it matters:**
Two to three sentences. What this changes or complicates in how we think about this topic. Not "this shows the importance of X" — what specifically it reveals that was not confirmed before, or what assumption it overturns.

**Credibility note:** [Any caveat about the source, methodology, or sample that the reader should know — commissioned research, small sample, single market only, etc. Honest and brief.]

---

**LinkedIn post angle:**

Brand: [LLD / yaroslava — whichever fits the finding better]
Pattern: [Pattern A / B / C / D from linkedin-voicewriter.md]

[The post — ready to use, formatted for LinkedIn, under 250 words, following the voicewriter rules. Includes the specific finding as evidence. Does not start with "A new study shows..." — starts closer to the argument or the situation the finding illuminates.]

---

### Finding 2 — [Topic Area]

[Same structure as Finding 1]

---

### Finding 3 — [Topic Area]

[Same structure as Finding 1]

---

**Agent note:**
- Topics that had strong research this week: [list]
- Topics with thin or low-quality results this week: [list]
- Recommended topic priority for next week's run: [list]
- Any recurring sources worth bookmarking: [note]

---

## Quality Check Before Saving

- Are all three findings from 2025 or 2026?
- Does each finding include a specific number, percentage, or documented behavioral pattern?
- Is each source peer-reviewed, university-affiliated, or documented-methodology research?
- Does each finding say something non-obvious?
- Are the post angles following the voicewriter rules — specific first line, one idea, no banned words or em-dashes?
- Is the credibility note honest — including any limitations of the research?

If any finding fails the non-obvious test or the specificity test: replace it. Three strong findings are better than three findings that fill the slots.