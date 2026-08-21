# Loan Assessment Agent (LangGraph)

A learning project built to understand three patterns that matter in agentic systems: typed shared state, bounded iteration, and human-in-the-loop re-entry.

## What it does

Takes a loan application and produces an assessment. Rather than a single model call, the agent works through a state graph — gathering evidence, scoring confidence, and refining its assessment across iterations until it either reaches sufficient confidence or hits a hard iteration cap.

## The patterns I built this to learn

**Typed state.** The graph passes a typed state object rather than loose strings, so every node has a contract for what it receives and returns. This is the thing that makes a multi-node agent debuggable — you can inspect state at any point instead of guessing what a prompt saw.

**Bounded refinement.** The agent loops to improve its own assessment, but the loop has a hard iteration cap. Unbounded self-refinement is the standard failure mode of agent loops — they either spin, or drift, or quietly burn tokens. Capping it is a design decision, not a limitation.

**Evidence and confidence tracking.** The state carries what the agent knows and how sure it is, so the decision to keep refining is made on tracked confidence rather than on the model's momentary self-assessment.

**Human-in-the-loop.** The graph can pause for human input — analyst notes, income verification — and re-enter with that new state. For a decision with real consequences, an agent that can hand back to a human at a defined checkpoint is more useful than one that always answers.

## Running it

Streamlit app. Needs a Gemini API key set in your environment.
