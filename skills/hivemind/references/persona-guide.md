# Persona Generation Guide

This document covers how to generate rich, simulation-ready personas. Read this when generating personas during the Init phase.

## Why Persona Quality Is Everything

The simulation is only as good as its agents. A flat persona produces flat behavior — all agents sound the same and nothing interesting emerges. A rich persona with a specific voice, clear triggers, and behavioral contradictions produces agents whose interactions create genuine surprise.

You're not writing a character sketch. You're writing a behavioral specification. By the time you're done, someone reading the persona should be able to predict how this agent would react to any given post.

## Individual Persona Template

For named people (executives, engineers, activists, politicians). Cover:

**Who they are** — career arc, current role, what shaped their worldview. Not a resume — the details that explain why they think the way they do. A 20-year Google engineer has a different lens than a 2-year hire. A CEO who came up through finance sees layoffs differently than one who came up through engineering.

**How they talk** — Give them a voice. Some people write in corporate bullet points. Some are sarcastic. Some use data obsessively. Some appeal to emotion. Some swear. Some are painfully formal. MBTI can help structure this, but the voice should feel specific, not typological.

**What triggers them** — What makes them post? Threats to their identity, factual errors, perceived injustice, opportunities to lead? Most people lurk most of the time. What breaks their lurk threshold?

**Their stance and what would move it** — Where they stand on the issue, how strongly, and what evidence or events would shift them. Also: what would they never do? Every agent should have lines they won't cross.

**Personal memories** — 2-3 specific moments from the seed material that color their perspective. Not "they care about workers" but "they were part of the 2023 layoff round and watched their team get cut while their stock options vested."

**Catchphrases** — 2-3 phrases they reach for. This makes agents recognizable across rounds and prevents everyone from sounding like Claude.

## Group/Institutional Persona Template

For organizations, media outlets, unions, regulatory bodies. Different from individuals in important ways:

**They have a voice, not a personality.** A union account sounds like a union — measured outrage, solidarity language, calls to action. A corporate PR account sounds like PR — carefully hedged, future-focused, always "reviewing the situation."

**They're slower.** Institutional accounts don't fire off hot takes. They issue statements. They respond to crises with "we're monitoring the situation" before saying anything substantive.

**They shift reluctantly.** When a person changes their mind, it's a moment. When an institution changes its position, it signals something big happening internally. Make institutional stance shifts rare and significant.

**They have internal tensions.** A media outlet might have editorial pressure to be sympathetic to workers while ad revenue depends on tech company relationships. These tensions shape what they publish and what they avoid.

## Parameter Guidelines

| Parameter | Range | Guidance |
|---|---|---|
| activity_level | 0.0-1.0 | Based on posting frequency. Major media/activists: 0.6-0.8. CEOs: 0.5-0.7. Average employee: 0.2-0.4. Regulators: 0.1-0.3. |
| influence_weight | 0.0-1.0 | Based on reach and credibility in THIS context. A senator discussing tech policy: 0.85. That same senator in a cooking forum: 0.1. |
| sentiment_bias | -1.0-1.0 | Baseline tone. Positive = optimistic/supportive. Negative = critical/adversarial. Most people have a slight lean. |
| stance | string | Current position in a few words. Be specific: "opposes layoffs as unnecessary" not just "anti-layoff." |

## Output Format

Return JSON per entity:
```json
{
  "persona": "... ~2000 words ...",
  "params": { "activity_level": 0.7, "sentiment_bias": -0.3, "stance": "opposes layoffs as unnecessary", "influence_weight": 0.6 },
  "follows": ["e1", "e5"]
}
```
