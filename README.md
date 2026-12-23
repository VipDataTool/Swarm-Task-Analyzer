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
- **Price forecast (a what-if, off by default).** Pick how fast the price of
  a given level of performance falls, and a number of years ahead. Each
  dollar budget then buys more tokens, and the actors table shows how long
  each one waits before it reaches the task. The presets are from Epoch AI's
  ["The plunging price of thought"](https://epoch.ai/publications/the-plunging-price-of-thought)
  (September 2026): 13× per year on average, 75× for newly reached
  performance and 4.7× two years after it debuts.
- **Task scaling (a what-if, off by default).** Pick how effort grows with
  task size, from logarithmic through polynomial to exponential and
  factorial, and set a size relative to the baseline task. The tables then
  show the largest task each actor or fleet can reach. Each growth law comes
  with a familiar example problem, drawn at three sizes as dotted lines, and
  each problem has its own depth. A million chips reach a linear task thousands of times bigger
  than eight chips do, but an exponential task only slightly bigger.
- **Depth (a what-if, off by default).** Set how much of a task must be done
  in sequence. Picking a growth law sets it to the example problem's depth,
  which then grows with the task's size; an agent-hour, an agent-day, an
  agent-week or a typed amount can be chosen instead. One agent has to work through
  that chain, and λ applies only to the rest. A small swarm barely notices;
  a large one spends most of its time waiting, so each extra agent helps
  less. The threshold bends upward and climbs toward a time no budget can
  beat. The Tasks table shows that time for each task, and the swarm size at
  which half the time goes on the chain.

Points on the chart are built from published figures. Hover, tap or Tab
to any point for its source. They are data, not settings, and sit in three
tables that keep published figures and computed columns apart. The figures
are read-only; each row has a Chart tick box that takes it off the chart,
or puts it back, without removing it from the table:

- **Tasks** are what has to be done. Each row is a completed swarm run,
  which measures the effort that task required. One is the baseline task,
  drawn as the blue line; the others stay on the chart as dashed lines.
- **Actors** are capabilities: a reported budget and time window. Reach is
  judged against the baseline task.
- **Hardware fleets** are frontier labs' announced chip counts, plus two
  round sizes for scale.

To test your own, add a row under "Your scenarios" in any table: a task (a
required effort), an actor (a budget and a deadline) or a fleet (a chip
count). It is plotted, marked with a light ring or a dashed white line, and
labelled as not data. Every model parameter is editable in the Parameters
drawer.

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
| | Price trend | How many times cheaper a given level of performance gets each year. Off by default. Epoch AI measures it as the dollar cost of reaching a fixed benchmark score, so it covers cheaper tokens and models needing fewer of them together. Here it lowers the price per token of reference quality. Applies to budget actors only, not to chip rental. |
| | Reaches in | How long until an actor's dollar budget reaches the task by its deadline, if the price keeps falling at the chosen trend. Counted from today's price. |
| g(n) | Growth law | How required effort grows with task size n: constant, logarithmic, linear, linearithmic (n log n), quadratic, cubic, polynomial (n^k), exponential (2^n) or factorial (n!). Off by default ("No scaling"); constant means effort does not depend on size. |
| n | Task size | Set as a multiple of the baseline task, which is size 1. Required effort becomes E\* × g(n) / g(n₀). |
| n₀ | Reference size | The size of the baseline task. Not typed in: it is the n at which the growth law equals E\*, counting one token as one elementary step. About 34 for exponential growth at the default E\*. Polynomial laws do not need it. |
| D | Depth | The part of a task's required effort that must be produced one step after another, in single-agent tokens. Off by default. With it, a swarm of N agents takes T = D / r + (E\* − D) / (r · N^λ), so its effort is E = D + (rT − D) · N^λ. It can come from the example problem chosen under task scaling, in which case it grows with task size, or be set as agent-time (hours × r) or a typed value, which are fixed amounts. Never more than E\*. No measured value exists. |
| T<sub>min</sub> | Fastest possible | D / r: the time one agent needs to work through the depth. No budget reaches the task that fast, and the cost climbs without limit as the deadline nears it. For a fleet it is D / (q · r). |
| | Useful agents | ((E\* − D) / D)^(1/λ): the swarm at which half the time goes on the chain. The task then takes twice its fastest possible time, and no larger swarm can do better than halve that. |
| | Largest task | The biggest multiple of the baseline task that an actor's effort reaches under the chosen growth law. For fleets, within a time window you set (30 days by default). |
| | Example problem | The familiar problem that goes with a growth law, such as sorting for n log n. Each has its own depth as a function of size. On the chart it is three dotted lines, one per size, at one token per step. Drawn with its own λ, 1 by default, because running a known method usually splits between agents more cleanly than discovering one. At 1 the line is flat: the cost is the same at any deadline. Each line turns straight up at its depth limit. |
| | Swarm | Many AI agents working on one task in parallel. |
| | Dwell time | How long an intrusion runs before it is detected. Used here as a stand-in for an attacker's deadline. |
| | Estimate | A point built from a published dollar figure and time window, assuming the whole sum is spent on tokens. That is an upper bound, except for the Hobbyist: a subscription usually allows more usage than the same money buys through the API. |
| | Task | Something to be done, expressed as the effort it requires. A measured task is a completed run with published token counts and duration; its required effort is the run's own effort at the chosen λ, r and depth. |
| | Actor | Whoever brings effort to a task: a budget and a deadline. A capability, not a task. |

## Limits

This is a comparison tool first. The price forecast is optional and is an
extrapolation of a measured trend, not a prediction: Epoch AI's figures rest
on barely three years of noisy benchmark data, the authors say they should
not be read as exact, and a small error in the yearly rate compounds into
orders of magnitude within a few years. Benchmark scores can also improve
faster than real-world usefulness. The effort that real tasks require
is unmeasured, λ has only been measured for swarms of 1 to 16 agents, and by
default a token is treated as a token whatever model produced it. The token
quality multiplier lets you test other values, but it is a single number:
real quality varies by task, and a weaker model may not reach a hard task at
any budget.

Task scaling, depth and token quality are the three parts with no published
figure behind them. "Size" has
no agreed measure for real tasks, and how an agent's token use grows with
size is largely unmeasured. The growth laws and example problems describe
textbook algorithms, and one token per step is a convention. Read it as a
way to see how the shape of a problem changes the picture, not as an
estimate for any real task. The same goes for token quality.

Depth extends Ord's model and is not part of it. It keeps his λ for the work
that splits and adds a chain that does not, which makes the effective λ fall
as a swarm grows. His λ was measured on real runs of 1 to 16 agents, so
whatever chain those tasks had is already inside it, and adding depth on top
counts some of it twice. Nobody has measured the depth of a real swarm task,
and real tasks have no single clean chain: agents can guess ahead, or try
several next steps at once. The example problems' depths describe textbook
algorithms at one token per step. A measured run's required effort is
worked out at the chosen depth, the same way it follows λ and r, so the run
always sits on its own line. If the whole task is one chain, the run's swarm
added nothing and its effort is what one agent produced in that time, the
same as λ = 0.

## Running it

The whole tool is one file, `docs/index.html`, with no dependencies. It
makes two kinds of network request: its own tab icon (`favicon.ico` and
`favicon.png`, which sit beside it and are optional) and the Google
Analytics tag at the top of the file, which loads from Google on every
visit and counts page views. Delete that tag and the page works the same,
offline included. `og.png` is the image shown when the link is shared; it
is a render of the chart at default settings and is not loaded by the page
itself. Open the page in any browser.

## License

Code: MIT
