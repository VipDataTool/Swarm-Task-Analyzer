# Swarm Task Analyzer

**Who can afford an AI-swarm capability, and by when?**

[Open the live demo](https://vipdatatool.github.io/swarm-task-analyzer/)

Toby Ord's essay [Swarm Scaling](https://www.tobyord.com/writing/swarm-scaling)
measures how much a swarm of AI agents gains from adding agents, using a
parallelisability exponent λ. This tool turns λ into a threat model. For a
task of a given difficulty, it shows which actors can reach it, given a token
budget, a deadline, a fleet of chips, or a power supply.

## What it shows

- **An affordability threshold.** An actor with budget B and deadline T can
  muster an effort of E = (rT)^(1−λ) · B^λ. Any budget and deadline above the
  curve reaches the task.
- **The price of speed.** λ is the exchange rate between money and time. A
  10x speedup costs about 3x the compute at λ = 0.68 and 12x at λ = 0.48.
- **Hardware fleets.** A fleet's budget grows with time, so the chart shows
  how long a given number of chips needs to reach the task.
- **Power limits.** Available power caps how many chips can run, which puts a
  floor on the time to reach any task.

Points on the chart are built from published figures: real swarm runs,
actors estimated from reported budgets and time windows, and frontier labs'
announced chip counts. Hover any point for its source. Every parameter is
editable.

## Glossary

| Symbol | Term | Definition |
| --- | --- | --- |
| λ | Parallelisability exponent | From 0 to 1. N agents achieve what one agent would in N^λ times as long. At 1, agents never get in each other's way; at 0, extra agents add nothing. |
| B | Token budget | The total tokens an actor can pay for. |
| T | Deadline | The time an actor has, in hours. |
| r | Rate | Tokens one agent produces per hour. |
| N | Agents | The number of agents a budget keeps running for the whole deadline: N = B / (rT). |
| E | Effort | What a swarm achieves, expressed as the tokens a single agent would need to do the same work. |
| E\* | Required effort | The effort a task needs. A free parameter: it has not been measured for real tasks. By default it is the effort of OpenAI's Navier–Stokes swarm at the chosen λ, so that run sits on the threshold. |
| B\*(T) | Affordability threshold | The cheapest budget that reaches the task by deadline T. On the chart, everything above this curve is within reach. Shown per actor as "Min. cost". |
| C | Capacity | Tokens per hour a hardware fleet produces. |
| T\* | Time to reach | How long a fleet must run to reach the task. |
| P | Power cap | The power available to a site. It limits how many chips can run, and so sets the fastest possible time to reach a task. |
| w | Power per chip | Watts one chip draws, including the rest of its server. |
| | Swarm | Many AI agents working on one task in parallel. |
| | Dwell time | How long an intrusion runs before it is detected. Used here as a stand-in for an attacker's deadline. |
| | Estimate | A point built from a published dollar figure and time window, assuming the whole sum is spent on tokens. That is an upper bound, except for the Hobbyist: a subscription usually allows more usage than the same money buys through the API. |
| | Real swarm run | A point with published token counts and duration. |

## Limits

This is a comparison tool, not a forecast. The effort that real tasks require
is unmeasured, λ has only been measured for swarms of 1 to 16 agents, and a
token is treated as a token whatever model produced it.

## Running it

The whole tool is one file, `docs/index.html`, with no dependencies and no
network requests. Open it in any browser.

## License

Code: MIT
