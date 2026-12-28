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
- **Power limits.** Available power caps how many chips can run, and so how
  many tokens any budget can turn into work by a deadline. The reach region
  stops at that line, which puts a floor on the time to reach any task.
- **Token quality (a what-if, 1 by default).** A multiplier for how much one
  token from the model a fleet runs is worth against one token from the
  frontier model behind the reference run. At 0.1, ten fleet tokens do the
  work of one, so every fleet takes ten times as long and costs ten times
  as much to rent.
- **Forecast (a what-if, off by default).** Pick how fast the price of a
  given level of performance falls, and a number of years ahead. The presets
  are from Epoch AI's
  ["The plunging price of thought"](https://epoch.ai/publications/the-plunging-price-of-thought)
  (September 2026): 13× per year on average, 75× for newly reached
  performance and 4.7× two years after it debuts. The rate splits into three
  parts that multiply to it. Everything is counted in today's tokens, so a
  task with no depth keeps its E\*; one with depth needs more, because its
  chain keeps its hours (see Algorithms below).
  - **Hardware** (1.37× per year by default; AI-chip compute per dollar
    doubles every 2.2 years per
    [Epoch AI](https://epoch.ai/research/ai-and-compute)): more tokens per
    dollar, per chip and per megawatt. Actors, fleets and the power cap all
    gain.
  - **Algorithms** (3× per year by default, from
    [Gundlach et al. 2026](https://arxiv.org/abs/2511.23455)): each token
    does more work, so an agent gets through r · a<sup>t</sup> of today's
    tokens an hour. Everyone gains, and tasks finish sooner, but never sooner
    than the depth allows: depth is consecutive hours, a requirement of the
    task like E\*, so the task minimum stays put. Faster agents get through
    more tokens in those hours, so the chain counts for more of today's
    tokens while the part that splits stays as it is: the task needs
    E\* − D₀ + D, where D₀ is the chain today and D the chain at the
    forecast rate. Depth and the complexity classes follow this one rule.
  - **Market**, the rest (competition, margins, the premium on new
    performance): it only lowers the API price, so it reaches dollar budgets
    but not chips. Chip prices and rents stay as entered.

  The actors table shows how long each dollar budget waits before it reaches
  the task.
- **Complexity (a what-if, off by default).** Draws six complexity classes
  as other tasks against the benchmark, each a pair: how its total work
  grows with size n, and how its span (the longest chain of dependent steps)
  grows. Map (work n, span 1), reduction (n, log n), parallel sort
  (n log n, log² n), matrix work (n^1.5, log n), dynamic programming
  (n², n) and a sequential chain (n, n). They are calibrated on the
  Anthropic C compiler run, the one benchmark with a published size: its
  required effort ÷ its 100,000 lines gives c, the tokens one step costs
  (about 1,000 at the defaults). A class at size n needs c · g(n) tokens of
  work, which sets its floor, and has a chain of c · S(n) tokens, which sets
  its task minimum. A ring marks each class's bend, where its useful agents
  run out. A class whose bend lies beyond the axes is named on its curve
  where that comes into view, and one that lies wholly beyond them is marked
  "beyond the chart" in the drawer. Choose a size of 1×, 10× or 100× the compiler: classes whose span
  grows with n see their task minimum march right, and no budget helps.
  Under a forecast each span stays fixed in hours, like Depth, so its tokens
  grow with the agent rate; the part of the work that splits stays in
  today's tokens. A sequential chain is all span, so it keeps its task
  minimum and its work grows instead.
- **Depth (a what-if, off by default).** Set how much of a task must be done
  in sequence, as consecutive hours of one agent's work: a slider with
  stops at 0.1 hour, 1 hour, 6 hours, then every 12 hours up to a week, or any typed number of hours. One agent has to work through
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
  round sizes for scale. A lab's square is hollow: its chip count is
  published, but where it sits on the chart is the model's estimate of when
  those chips reach the task, and it moves with every setting. A solid
  point is a published value drawn where it was measured.

To test your own, add a row under "Your scenarios" in any table: a task (a
required effort), an actor (a budget and a deadline) or a fleet (a chip
count). It is plotted, marked with a light ring or a dashed white line, and
labelled as not data. Every model parameter is editable in the Parameters
drawer.

## Glossary

| Symbol | Term | Definition |
| --- | --- | --- |
| λ | Parallelisability exponent | From 0 to 1. N agents achieve what one agent would in N^λ times as long. At 1, agents never get in each other's way; at 0, extra agents add nothing. |
| B | Token budget | The total output tokens an actor can pay for. Every token count in the tool is output tokens; prices are whole-run cost per output token, so they include what input tokens cost. |
| T | Deadline | The time an actor has, in hours. |
| r | Rate | Output tokens one agent produces per hour. By default the Navier–Stokes swarm's average: 130 billion ÷ (10,000 agents × 88 hours), about 1.48e5. OpenAI gives the group as on the order of 10,000 agents at its largest and counts the 88 hours from the first agents launched on any problem, so the true average is probably higher. |
| N | Agents | The number of agents a budget keeps running for the whole deadline: N = B / (rT). |
| E | Effort | What a swarm achieves, expressed as the tokens a single agent would need to do the same work. |
| E\* | Required effort | The effort a task needs. A free parameter: it has not been measured for real tasks. By default it is the effort of OpenAI's Navier–Stokes swarm at the chosen λ, so that run sits on the threshold. That run is the Navier–Stokes problem's own 130 billion output tokens; the 300 billion often quoted cover every problem OpenAI attempted. |
| B\*(T) | Affordability threshold | The cheapest budget that reaches the task by deadline T. On the chart, everything above this curve is within reach. Shown per actor as "Min. cost". |
| C | Capacity | Tokens per hour a hardware fleet produces. |
| T\* | Time to reach | How long a fleet must run to reach the task. |
| P | Power cap | The power available to a site. It limits how many chips can run, so no budget above the tokens they generate by the deadline can be spent. That sets the fastest possible time to reach a task. |
| w | Power per chip | Watts one chip draws, including the rest of its server. |
| q | Token quality | The worth of one token from the fleet's model, relative to one from the frontier model behind the reference run and Ord's λ. 1 by default, which treats them as equal. Applies to fleets only; budget actors buy frontier tokens. No measured value exists. |
| g | Forecast rate | How many times cheaper a given level of performance gets each year. Off by default. Epoch AI measures it as the dollar cost of reaching a fixed benchmark score, so it covers cheaper tokens and models needing fewer of them together. Split here as g = h · a · m. After t years the API price of today's tokens is p₀ / g<sup>t</sup>. |
| h | Hardware rate | Tokens per dollar, chip and watt, per year. 1.37× by default (Epoch AI). After t years a chip or a megawatt yields (h · a)<sup>t</sup> of today's tokens. |
| a | Algorithm rate | Work per token, per year. 3× by default (Gundlach et al.). After t years an agent produces r · a<sup>t</sup> of today's tokens an hour. |
| m | Market | g / (h · a): competition and margins. Moves only the API price. |
| | Reaches in | How long until an actor's dollar budget reaches the task by its deadline, if the price keeps falling at the chosen trend. Counted from today's price. |
| n\* | Benchmark size | The C compiler's 100,000 lines: the only published size among the measured runs. |
| c | Tokens per step | E\* of the C compiler run ÷ n\*. Assumes the compiler's effort grows in step with its lines. |
| g(n), S(n) | Work and span | A complexity class: total steps, and the longest chain of steps that must follow one another. Textbook bounds, not measurements. |
| D | Depth | The part of a task's required effort that must be produced one step after another, in single-agent tokens. Off by default. With it, a swarm of N agents takes T = D / r + (E\* − D) / (r · N^λ), so its effort is E = D + (rT − D) · N^λ. It is set as consecutive hours of one agent's work, so D = hours × r. Never more than E\* today. Under a forecast the hours stay and r grows, so D grows and the task's effort grows by the same amount. No measured value exists. |
| T<sub>min</sub> | Task minimum | D / r, the depth's consecutive hours: the time one agent needs to work through the depth. No budget reaches the task that fast, and the cost climbs without limit as the deadline nears it. For a fleet it is D / (q · r). |
| | Useful agents | ((E\* − D) / D)^(1/λ): the swarm at which half the time goes on the chain. The task then takes twice its fastest possible time, and no larger swarm can do better than halve that. |
| | Swarm | Many AI agents working on one task in parallel. |
| | Dwell time | How long an intrusion runs before it is detected. Used here as a stand-in for an attacker's deadline. |
| | Estimate | A point built from a published dollar figure and time window, assuming the whole sum is spent on tokens. That is an upper bound, except for the Hobbyist: a subscription usually allows more usage than the same money buys through the API. |
| | Task | Something to be done, expressed as the effort it requires. A measured task is a completed run with published token counts and duration; its required effort is the run's own effort at the chosen λ and r. Depth does not change it today; under a forecast the chain adds to it. |
| | Actor | Whoever brings effort to a task: a budget and a deadline. A capability, not a task. |

## Limits

This is a comparison tool first. The forecast is optional and is an
extrapolation of measured trends, not a prediction. Its split is an
assembly: no source divides Epoch AI's rate into hardware, algorithms and
the market, so the three parts come from different studies measured on
different things, and each has a wide range (the training-side algorithmic
rate alone spans roughly 1.8× to 5.3× per year). Part of the algorithmic
gain comes from smaller models, which make tokens cheaper rather than worth
more, so treating it all as work per token overstates the speed-up somewhat.
Applying hardware gains to a fleet assumes its chips are replaced as they
age; the fleet rows are counts taken today. Beyond that: Epoch AI's figures rest
on barely three years of noisy benchmark data, the authors say they should
not be read as exact, and a small error in the yearly rate compounds into
orders of magnitude within a few years. Benchmark scores can also improve
faster than real-world usefulness. The effort that real tasks require
is unmeasured, λ has only been measured for swarms of 1 to 16 agents, and by
default a token is treated as a token whatever model produced it. The token
quality multiplier lets you test other values, but it is a single number:
real quality varies by task, and a weaker model may not reach a hard task at
any budget.

Depth, token quality and the complexity classes have no published figure
behind them beyond the compiler's size and duration. The classes rest on a
linear calibration, about 1,000 tokens per line of the compiler, and treat
one step of an algorithm as costing one line's worth of tokens, which it
need not. The compiler run does rule one class out for itself: it finished
in 336 hours, so its span is at most 336 hours, half the 28 days a
sequential chain of its 100,000 lines would need. Read them as ways to see how the picture changes, not as estimates for
any real task.

Depth extends Ord's model and is not part of it. It keeps his λ for the work
that splits and adds a chain that does not, which makes the effective λ fall
as a swarm grows. The two describe different things: λ is how much agents
get in each other's way, depth is how the task itself is built. His λ was
measured on runs of 1 to 16 agents, where a chain of any length that fits
the run barely binds, so depth adds what those runs could not show: the
point where more agents stop helping. Nobody has measured the depth of a real swarm task,
and real tasks have no single clean chain: agents can guess ahead, or try
several next steps at once. A measured run fixes its task's required effort with no depth: the run is
the measurement, and depth is a what-if about the task. With depth off, the
run is a solid diamond fixed where it sat. With depth on, the diamond turns
hollow and moves to the same task at that depth run by its useful agents: half the time on the chain and
half on the shared work, at T = 2D / r and B = 2 · N · D. That point sits on
the threshold where it bends toward the task minimum, and it moves along the
line as depth changes.

## Running it

The whole tool is one file, `index.html`, with no dependencies. It
makes two kinds of network request: its own tab icon (`favicon.ico` and
`favicon.png`, which sit beside it and are optional) and the Google
Analytics tag at the top of the file, which loads from Google on every
visit and counts page views. `og.png` is the image shown when the link is shared; it
is a render of the chart at default settings and is not loaded by the page
itself. Open the page in any browser.

## License

Code: MIT
