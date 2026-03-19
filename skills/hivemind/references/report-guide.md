# Report Generation Guide

How to turn a completed simulation into an insightful HTML report. Read this during the Report phase.

## The Goal

The report should read like an analyst's briefing about a social dynamics scenario. Lead with the most surprising finding, not a chronological summary. The reader should understand not just *what* happened but *why* — and what it tells them about how similar real-world situations might unfold.

## Four-Phase Process

### Phase 1: Find the Story

Before writing anything, read the entire simulation transcript. Look for:

- **The biggest surprise** — what happened that you wouldn't have predicted at round 1?
- **The pivotal moment** — which specific post or event changed the trajectory?
- **The most dramatic arc** — which agent changed the most? Which stayed stubbornly fixed?
- **The coalition that formed** — did agents group up? Did expected allies fracture?
- **The narrative that won** — how did the dominant framing evolve?

Design 3-5 report sections around these findings. Name each section after what happened: "The Whistleblower Effect (Rounds 6-9)" not "Phase 2 Analysis."

### Phase 2: Write Each Section

For each section:
- **Quote agents directly.** The most compelling evidence is what agents actually said. "According to the simulation, tensions rose" is weak. "'Sustainability means nothing without the people who built it' — Marcus Webb, Round 3" is strong.
- **Show the trajectory, not just the endpoint.** Don't say "Marcus opposed the layoffs." Say "Marcus started cautious (confidence 0.6 in Round 1), hardened after Sarah's dismissive post (0.82 in Round 3), and became the coalition leader by Round 7 (0.95)."
- **Name the mechanism.** Why did this dynamic emerge? Was it a cascade (one post triggered five reactions)? A reframe (someone changed how the issue was framed)? A coalition (aligned agents amplified each other)?

### Phase 3: Interview Pivotal Agents

Select 3-5 agents who drove the dynamics:
- Most dramatic stance shift
- Highest influence / narrative shaper
- Coalition leader
- Surprise voice (unexpected influence from a low-power agent)
- The holdout (agent who never shifted despite pressure)

For each, write 150-200 words in first person, in their voice. They reflect on what happened, what surprised them, and what they think comes next. Draw on their persona and their opinion_history.

### Phase 4: Scenario Assessment

What does it all mean? Three elements:
1. **Most likely trajectory** — if these dynamics continued, where would they lead?
2. **Alternative paths** — what could change the outcome? What wildcards exist?
3. **What the simulation can't tell you** — be honest about the limits

## HTML Output

Self-contained, single file, dark theme:
- Background: #09090e
- Text: #e0e0f0
- Accent: #7b68ee (purple)
- Surface cards: #111118 with #252540 borders

Required elements:
1. Header: simulation name, agent count, rounds, model, date
2. Executive summary: 3-4 sentences, the single most important takeaway
3. Opinion trajectory visualization: for each major agent, show stance confidence per round as a visual element (colored bars, dots on a timeline, gradient indicators)
4. The 3-5 analysis sections with agent quotes and round references
5. Agent interview cards: photo placeholder, name, initial→final stance, their first-person reflection
6. Scenario assessment
7. Per-round timeline: condensed view with key action and snapshot per round
8. Disclaimer: "This report presents scenario explorations based on simulated agent behavior. It is not a prediction. Not financial advice."
