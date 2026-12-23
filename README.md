# Swarm Task Analyzer

**Who can afford an AI-swarm capability, and by when?**

[Open the live demo](https://swarm-task-analyzer.com/)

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
- **Token quality (a what-if, 1 by default).** A multiplier for how much one
  token from the model a fleet runs is worth against one token from the
  frontier model behind the reference run. At 0.1, ten fleet tokens do the
  work of one, so every fleet takes ten times as long and costs ten times
  as much to rent.
- **Task scaling (a what-if, off by default).** Pick how effort grows with
  task size, from logarithmic through polynomial to exponential and
  factorial, and set a size relative to the reference task. The tables then
  show the largest task each actor or fleet can reach, and the chart draws
  familiar problems of that type as dotted reference lines, such as counting
  to a billion or guessing a 40-bit key. A million chips reach a linear task
  thousands of times bigger than eight chips do, but an exponential task
  only slightly bigger.

Points on the chart are built from published figures: real swarm runs,
actors estimated from reported budgets and time windows, and frontier labs'
announced chip counts. Hover, tap or Tab to any point for its source. Every parameter is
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
| q | Token quality | The worth of one token from the fleet's model, relative to one from the frontier model behind the reference run and Ord's λ. 1 by default, which treats them as equal. Applies to fleets only; budget actors buy frontier tokens. No measured value exists. |
| g(n) | Growth law | How required effort grows with task size n: constant, logarithmic, linear, linearithmic (n log n), quadratic, cubic, polynomial (n^k), exponential (2^n) or factorial (n!). Off by default ("No scaling"); constant means effort does not depend on size. |
| n | Task size | Set as a multiple of the reference task, which is size 1. Required effort becomes E\* × g(n) / g(n₀). |
| n₀ | Reference size | The size of the reference task. Not typed in: it is the n at which the growth law equals E\*, counting one token as one elementary step. About 34 for exponential growth at the default E\*. Polynomial laws do not need it. |
| | Largest task | The biggest multiple of the reference task that an actor's effort reaches under the chosen growth law. For fleets, within a time window you set (30 days by default). |
| | Example problem | A dotted line on the chart: the threshold of a familiar problem of the chosen type, at one token per step. |
| | Swarm | Many AI agents working on one task in parallel. |
| | Dwell time | How long an intrusion runs before it is detected. Used here as a stand-in for an attacker's deadline. |
| | Estimate | A point built from a published dollar figure and time window, assuming the whole sum is spent on tokens. That is an upper bound, except for the Hobbyist: a subscription usually allows more usage than the same money buys through the API. |
| | Real swarm run | A point with published token counts and duration. |

## Limits

This is a comparison tool, not a forecast. The effort that real tasks require
is unmeasured, λ has only been measured for swarms of 1 to 16 agents, and by
default a token is treated as a token whatever model produced it. The token
quality multiplier lets you test other values, but it is a single number:
real quality varies by task, and a weaker model may not reach a hard task at
any budget.

Task scaling and token quality are the two parts with no published figure
behind them. "Size" has
no agreed measure for real tasks, and how an agent's token use grows with
size is largely unmeasured. The growth laws and example problems describe
textbook algorithms, and one token per step is a convention. Read it as a
way to see how the shape of a problem changes the picture, not as an
estimate for any real task. The same goes for token quality.

## Running it

The whole tool is one file, `docs/index.html`, with no dependencies and no
network requests. Open it in any browser.

## License

Code: MIT
