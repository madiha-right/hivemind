---
name: hivemind
description: "Use when the user explicitly invokes /hivemind or asks to run a social simulation. This skill is NOT auto-triggered by keywords — it requires deliberate invocation. The user must either use the /hivemind command or clearly state they want to run a multi-agent social simulation with personas, rounds, and a report."
---

# Social Simulation

Create a living simulation where AI agents with distinct personas debate, react, and shift opinions — revealing how social dynamics might unfold around a scenario.

This skill is inspired by [MiroFish](https://github.com/666ghj/MiroFish), adapted for Claude Code. It produces scenario explorations, not predictions.

## How It Works

You build a tiny social media world: extract stakeholders from seed material, give each one a rich persona with opinions and behavioral quirks, then let them interact for multiple rounds. High-influence agents tend to speak first and set the tone. Others react, form coalitions, shift stances. After the simulation, generate an HTML report analyzing what emerged.

The value isn't in any single agent's opinion — it's in the *dynamics*: who influenced whom, what coalitions formed, where the narrative shifted, and what the tipping points were.

## The Five Phases

**Init** → **Run** → **Inject** (optional) → **Interview** (optional) → **Report**

Detect which phase the user needs from context. If they provide seed material, start Init. If they say "run," start Run. If they ask "what if [event]," that's Inject. If they want to talk to an agent, Interview. If they want results, Report. If they give you everything in one message, run the full pipeline.

### Init: Build the World

Read the seed material (article, document, scenario description, or just a topic the user describes).

**Step 1 — Extract stakeholders.** Identify every person, organization, media outlet, advocacy group, regulatory body, or other actor who would have an opinion and voice it publicly. Think broadly: who has skin in the game? Who reports on it? Who regulates it? Who's affected? Aim for 5-30 entities depending on the scenario's complexity.

The crucial constraint: every entity must be something that could post on social media. "Economic anxiety" is not an entity. "The Alphabet Workers Union" is.

**Step 2 — Map relationships.** How do these entities connect? Who manages whom, opposes whom, funds whom, reports on whom? Build a knowledge graph as JSON (entities array + relations array).

**Step 3 — Generate personas.** For each entity, generate a rich persona (~2000 words). Read `references/persona-guide.md` for the detailed template — but the essence is: give each agent a distinct voice, specific behavioral quirks, clear stance, and enough backstory that their simulation behavior feels inevitable rather than random.

Each persona gets behavioral parameters:
- `activity_level` (0-1): How often they engage. CEO = 0.7, lurker employee = 0.2
- `influence_weight` (0-1): How much their posts shape others. Major media = 0.8, junior staffer = 0.15
- `stance`: Their position on the central issue
- `sentiment_bias` (-1 to 1): Baseline emotional tone
- `follows`: Who they pay attention to (derived from graph relationships)

**Step 4 — Confirm with user.** Use AskUserQuestion to ask:
- Model choice: opus (deepest reasoning) / sonnet (balanced, recommended) / haiku (fastest)
- Simulation depth: Quick (10 rounds) / Standard (20) / Deep (30) / Custom

Show the agent roster and estimated time before proceeding. Each agent subagent call takes ~5-10 seconds. With 3 batch steps per round:

| Config | Estimated time |
|---|---|
| 10 agents, 5 rounds | ~10-15 min |
| 20 agents, 10 rounds | ~20-30 min |
| 50 agents, 20 rounds | ~2-3 hrs |
| 100 agents, 20 rounds | ~4-6 hrs |

Context is not the bottleneck — each agent runs in its own isolated context. The constraint is time (number of sequential batch steps × agents per batch).

**Step 5 — Write state.** Save to `hivemind/{name}.json`. Create the directory if needed.

### Run: Simulate Rounds

Each round, agents see recent posts and decide what to do. The simulation creates emergent dynamics through three mechanisms: influence-weighted batching, feed filtering, and knowledge graph feedback.

**Per round:**

1. **Activate agents** — each agent's `activity_level` determines the probability they're active this round. Not everyone participates every round.

2. **Batch by influence** — split active agents into early/mid/late batches. High-influence agents (0.8+) have 70% chance of being in the early batch. Low-influence agents (below 0.3) have 60% chance of being late. This matters because early movers set the tone and late movers react to it.

3. **Process each batch — spawn one fresh subagent per agent, parallel within batch.**

   This matches MiroFish/OASIS architecture: each agent is a stateless, independent LLM call. The agent receives its persona + state from JSON (like MiroFish reads from Zep/Neo4j), produces one action, and is done. The JSON state file is the external memory — it replaces Zep Cloud.

   Every active agent gets its own subagent. If there are 20 active agents in a round, you spawn 20 subagents across the 3 batch steps. No shortcuts — never put multiple agents into a single subagent call.

   **How to dispatch a batch:** Read `agents/hivemind-agent.md` once and hold its content. Then for EACH agent in the batch, make a separate Agent tool call — all in the same message so they run in parallel. For example, if the early batch has 7 agents, you make 7 Agent tool calls in one message. Each call gets:
   - `model`: the user's chosen model (e.g., `"sonnet"`)
   - `prompt`: paste the full content of `agents/hivemind-agent.md` at the top, followed by this specific agent's context:
     1. The round number
     2. This agent's persona, params, last 3 opinion_history entries from the JSON state, and follows list
     3. The feed this agent can see: posts from last 2 rounds by agents they follow, trending posts (high reaction count), relevant graph context, injected events, and (for mid/late batches) the actions from earlier batches this round
     4. Post ID format: `r{round}_a{agent_id}_{index}`

   **What comes back from each agent:** a single JSON object with: agent_id, action, target_post, content, reasoning, opinion_update, new_follows. Validate before committing (action must be in vocabulary, target_post must reference a real post ID for COMMENT/REACT/AMPLIFY/FOLLOW).

   **Partial batch failures:** If some agents in a parallel batch return valid results and others fail or return malformed JSON, keep the valid ones and treat the failed agents as DO_NOTHING for this round. Log which agents failed. Only retry if the ENTIRE batch fails.

   **Three sequential steps per round — parallel within each:**
   - Dispatch ALL early batch agents in parallel (one Agent call per agent, all in one message) → wait for all to complete → collect results → update JSON state
   - Add early batch actions to the feed
   - Dispatch ALL mid batch agents in parallel → wait → collect → update state
   - Add mid batch actions to feed
   - Dispatch ALL late batch agents in parallel → wait → collect → update state

   The user sees multiple agents running simultaneously. Between batches, state is written to JSON so the next batch's agents read fresh data — just like MiroFish updates Zep between rounds.

4. **Update the world** — after all batches complete:
   - Extract emergent entities/relations from this round's actions (one LLM call: "What new groups, alliances, or dynamics emerged?"). Append to graph with `emerged_at_round` marker.
   - Generate round snapshot: dominant sentiment, opinion clusters, key shift, 2-3 notable post quotes.
   - Update each agent's opinion_history and follows.
   - Aggregate reactions (REACT actions populate target posts' reactions arrays).

5. **Write state** — save only after ALL steps succeed (round-level atomicity). Show brief summary.

**Context management:** The JSON state file is your Zep/Neo4j — it's where all agent memory lives between rounds. Each round: read the state, extract what each agent needs (their persona, opinion_history, follows, the feed), dispatch agents, collect results, write updated state back. Individual subagents are lightweight — each only receives ONE agent's data, not the full state. The orchestrator holds the full picture and feeds each agent only what it needs to see.

**The orchestrator must run the simulation loop in the foreground.** Never delegate rounds to a background agent. Background agents cannot spawn subagents, which means they always fall back to the single-agent shortcut — one agent role-playing all personas instead of independent agents per persona. A plugin hook will block any attempt to run simulation rounds in the background.

**Resume:** If loading a state where `meta.status` is `running` and rounds remain, offer to resume.

**Stagnation:** If 3 consecutive rounds produce zero actions, tell the user and offer: inject an event, end early, or continue.

**Errors:** If a batch subagent fails, retry once. If retry fails, inform user with options: retry the round, skip it, or end the simulation.

### Inject: Shock the System

User describes an event → append to `events` array with `injected_at_round` = next round → it appears in ALL agents' feeds next round regardless of follow lists.

### Interview: Talk to an Agent

Load the agent's full persona + complete opinion_history. Roleplay as them in first person. This is conversational only — doesn't affect state or future rounds.

### Report: Analyze What Emerged

Read `references/report-guide.md` for the full process. The short version:

1. **Plan sections** (3-5) based on what actually emerged — not generic headers
2. **Synthesize** each section: opinion trajectories, coalitions, turning points, narrative evolution. Use agent quotes.
3. **Interview** 3-5 pivotal agents in first person
4. **Assess scenarios** — what the dynamics suggest, alternative outcomes, key uncertainties
5. Generate self-contained HTML (dark theme, CSS visualizations, agent cards, timeline)
6. Write to `hivemind/{name}-report.html`, open in browser

Include disclaimer: "This report presents scenario explorations based on simulated agent behavior. It is not a prediction."

## State Schema

JSON at `hivemind/{name}.json` with these top-level keys:
- `meta`: schema_version, name, created, seed_file, status, current_round, total_rounds, model
- `graph`: ontology (entity_types + relation_types), entities (with emerged_at_round), relations (with emerged_at_round)
- `agents`: id, entity_id, name, type (individual/group), persona, params, follows, opinion_history
- `rounds`: round number, active_agents, batches (early/mid/late), actions (with post IDs as `r{round}_a{agent_id}_{index}`), snapshot, graph_updates
- `events`: injected_at_round, content

## What This Isn't

This produces scenario explorations, not predictions. No social simulation system — including MiroFish — has published validated accuracy benchmarks. Agents are LLM-generated personas, not real people. They're systematically more polite and articulate than humans, and they herd more than real crowds do. Use this to stress-test ideas and surface blind spots, not to bet money.
