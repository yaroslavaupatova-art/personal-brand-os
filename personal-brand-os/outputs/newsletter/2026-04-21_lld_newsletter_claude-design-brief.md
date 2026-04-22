# The Brief You Didn't Write

*What Claude Design actually tests — and it's not the tool*

---

The client's question was framed as a question about tools, but it had a budget logic underneath it that I recognized immediately: "Do we actually need a designer, or can AI handle the landing pages now?" I told them I'd run a proper test before answering, which was true, and also a way of deferring a conversation I suspected was going to end up being about their brief rather than their designer.

---

The first prompt was reasonable-sounding, the kind of thing that feels like enough until you see what it produces:

```
Create a modern landing page for [product].
Structure: hero, features, social proof, CTA.
Style: clean, minimal, SaaS.
Target audience: [describe briefly].
Goal: get users to sign up.
```

Output arrived in seconds — correct structure, all sections present, visually clean enough that if you weren't paying close attention you might not immediately see what was wrong with it.

![First output — correct structure, flat execution](screens/screen-01.png)

The problem was that it looked exactly like a landing page without functioning like one. Every element carried the same visual weight, nothing pulled focus, the headline could have been written for any company operating in the same category, and the CTA existed on the page without doing any of the work a CTA is supposed to do. The sections were in the right order and completely disconnected from any reason a visitor would care about what they were reading. In marketing terms, it was a deck that looked like a strategy without being one.

---

So I rewrote the prompt with the brief that should have existed before I opened the tool:

```
Create a high-converting landing page for [product].

Target audience: [specific user, their problem, context]
Main goal: [desired action]
Key value proposition: [why this product matters]

Requirements:
- Strong visual hierarchy
- Guide the user step-by-step
- Emphasize the main CTA
- Make sections logically connected

Sections:
1. Hero with specific value proposition
2. Problem → Solution
3. Key benefits (not just features)
4. Social proof
5. Final CTA with urgency
```

![Second output — better structure, still no strategic thinking](screens/screen-02.png)

The sections connected more logically, the hierarchy improved, the page started to feel like it was trying to accomplish something rather than just demonstrate that it knew what sections a landing page is supposed to have. Still not right, because I still hadn't answered the question underneath all of it: who is this person when they land here, what do they already believe, and what specifically needs to shift before they'll act?

---

Third attempt, and this time I stopped describing what I wanted the design to look like and started describing what the user needed to experience moving through it:

```
Act as a UX/UI designer.

Design a landing page for [product].

Context:
- Target audience: [detailed]
- Their main problem: [specific]
- Desired outcome: [what they want]
- Business goal: [conversion]

Instructions:
- Prioritize content by importance
- Guide user attention top to bottom
- Make the primary CTA stand out
- Each section leads logically to the next
- Avoid generic layouts

Explain your layout decisions.
```

![Third output — the first one worth working with](screens/screen-03.png)

This was the first output I could actually use, and the reason it worked had nothing to do with prompt craft — it was that by the time I wrote that third version, I had done the thinking the original brief was supposed to contain. (I'll add, because intellectual honesty requires it: I had not done that thinking for my own landing page either. I noticed this at approximately 11pm while drafting this piece.)

---

Here is where design stops being the subject.

Every marketing team I've worked with in the last few years has had a brief problem, not a design problem or a copywriting problem or an agency relationship problem, even if that's how it usually gets named. The briefs look like briefs — they have audience sections and objective sections and key messaging sections — but they're full of things that sound like strategy while actually being wishful thinking written in professional language. "We want to be seen as a trusted partner in the space." "Our audience values authenticity." "The campaign should feel premium but approachable." None of that tells a designer, a copywriter, or an AI what to actually make.

What happens with a human designer is that they ask clarifying questions, push back a little, read between the lines, and use experience with similar products to fill in what the brief left out. A good agency rewrites the brief in the first meeting and calls it a kickoff. They are compensating for the gap using judgment and intuition and relationship management, and the output comes back better than it should given what they were handed, so the team walks away thinking the brief was fine.

Claude Design doesn't compensate. It generates from exactly what you gave it, and when what you gave it was thin, the output reflects that with a speed and clarity that makes it difficult to attribute to anything other than the input. The gap between what you expected and what came back is the same size as the thinking you skipped, rendered in a layout, returned in forty seconds.

That is uncomfortable in a specific way that turns out to be useful: the tool is a faster, cheaper, considerably less diplomatic version of what was always happening. You either bring the thinking or you get something that looks right until someone tries to use it for its actual purpose.

---

Once the base was workable, the iteration prompts did the real work — each one targeting a specific failure rather than asking for general improvement:

When the hierarchy was still flat:

```
Improve this layout:
- Make the most important elements stand out more
- Reduce visual noise
- Create clearer hierarchy
```

When the CTA wasn't pulling:

```
Optimize for conversion:
- Strengthen the main CTA
- Improve value proposition clarity
- Reduce distractions
```

When sections felt disconnected:

```
Analyze the user journey:
- Does the page guide the user logically?
- Improve transitions between sections
- Make the flow more intuitive
```

When it still felt like a template:

```
Make this design less generic:
- Add unique structure or layout ideas
- Improve differentiation
- Avoid common template patterns
```

![Final output after iteration](screens/screen-04.png)

What that iteration process actually is, once you're doing it, is the rest of the brief written in reverse — you see the output, you identify what's missing, you name it explicitly, and you run it again. Which is a functional way to arrive at a brief. It's just slower and more expensive when you're paying an agency to hold the mirror for you.

---

The answer I gave the client was that yes, Claude Design works in the cycle, and no, it doesn't replace the strategy work that was supposed to happen before anyone opened a design tool. The tool isn't the shortcut they were looking for, because the brief was always supposed to be the shortcut and it wasn't doing that job. What's different now is that you find out immediately, in a way that's hard to attribute to the tool or the team or the creative execution or the vendor not understanding the brand.

The teams that are going to struggle most with AI design tools are the same teams that have been struggling with briefs for years and calling it something else. The AI just makes the actual problem visible faster, without the professional courtesy of pretending it's anything other than what it is. The budget savings are real. The strategic shortcut is not, and those two things are going to keep getting confused with each other for longer than they should.

---

*The client had a better brief by the end of that call. Not because I told them to write one — because I showed them the first output and asked what was wrong with it. They knew immediately, the way people always know when they're actually looking at the thing instead of the version they planned to build. The brief was always the problem.*

---

---

**PREVIEW POST (LinkedIn)**

A client asked if they could cut the designer and use AI for landing pages instead. I said I'd test it before answering, which was true, and also a way of deferring a conversation I suspected was really about their brief.

First prompt, reasonable-sounding. Output looked right — correct structure, clean layout, all the sections where they should be. It was also completely flat: no hierarchy, no argument, no reason to stay on the page.

So I rewrote the prompt. Then again. By the third version I realized I wasn't improving the prompt — I was writing the brief that should have existed three weeks earlier.

That's the thing about AI design tools that doesn't get said clearly enough: they don't cover for thin briefs the way a designer does. They give you exactly as much as you brought, which means the first output is often a more honest diagnostic of your strategy than three rounds of revisions with a human ever are.

This month's LLD is about the brief problem — why it shows up every time a marketing team picks up a new AI tool, and why they keep calling it something else.

[link]

---

**SUBJECT LINE OPTIONS**

1. The brief was always the problem
2. What AI design actually tests
3. Claude Design gave me exactly what I brought

---

**AGENT NOTE**

Revised for sentence rhythm — longer, more connected sentences throughout, short ones used only where contrast is intentional. Marketing is the spine; the design test is the vehicle. Self-implication retained (the parenthetical about her own landing page). Screenshots at `screens/screen-01.png` through `screens/screen-04.png` — replace with actual files.
