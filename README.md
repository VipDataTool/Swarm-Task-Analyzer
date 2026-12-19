# Swarm Threat Analyzer

**Who can afford an AI-swarm capability, and by when?**

[Open the live demo](https://vipdatatool.github.io/swarm-threat-analyzer/)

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

## Limits

This is a comparison tool, not a forecast. The effort that real tasks require
is unmeasured, λ has only been measured for swarms of 1 to 16 agents, and a
token is treated as a token whatever model produced it.

## Running it

The whole tool is one file, `docs/index.html`, with no dependencies and no
network requests. Open it in any browser.

## License

Code: MIT.
