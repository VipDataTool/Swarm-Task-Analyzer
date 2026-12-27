# From swarm scaling to a threat model: who can afford a capability and within what constraints?

Dec 19, 2026 ·  Eric Ostrander

## Summary

Toby Ord’s essay [Swarm Scaling](https://www.tobyord.com/writing/swarm-scaling) measures how much a swarm of AI agents gains from adding agents, using a parallelisability exponent λ between 0.48 and 0.68. This report turns that exponent into a threat model: for a task of a given difficulty, which actors can reach it, and by when.

- **λ is an exchange rate between money and time.** An actor with a token budget B and a deadline T can muster a single-agent-equivalent effort of E = (rT)^(1−λ) · B^λ. A task is within reach when E meets the effort it requires.
- **Swarms buy speed, never a cheaper capability.** In this model, one agent running longer always reaches a task for fewer tokens. Swarms change who can do something only when a deadline binds.
- **Hardware access reshapes the picture.** At default settings, one rented 8-chip server reaches a Navier–Stokes-scale task in about five weeks for roughly $31,000. A frontier lab’s fleet reaches it in under half an hour. Available power caps how many chips can run, which puts a floor on that time.
- **Falling prices bring small actors within reach on a schedule.** Epoch AI finds that the cost of a given level of AI performance falls about 13x per year. At that rate a median ransom reaches the reference task in about 2.2 years, and a $200 subscription in about 4.1.

The model is a comparison tool, and its price forecast extrapolates a measured trend; it does not predict. The effort that real tasks require is unmeasured, and λ has only been measured for swarms of 1 to 16 agents.

## Background: Ord’s swarm scaling result

Ord finds that N agents working in parallel achieve about as much as one agent working N^λ times as long. The exponent λ runs from 0 (extra agents add nothing) to 1 (perfectly parallel work). Economists call it the “stepping on toes” parameter.

He estimates λ from OpenAI’s published charts for GPT 5.6 Sol, which compare swarms of 1, 4 and 16 agents:

| Benchmark | λ | 90% interval |
| --- | --- | --- |
| BrowseComp | 0.68 | 0.63 to 0.76 |
| SEC-Bench Pro | 0.57 | 0.52 to 0.61 |
| Terminal-Bench | 0.48 | 0.40 to 0.57 |

Two consequences matter here. Growing a swarm by a factor of N speeds the work up by N^λ but uses N^(1−λ) times the compute, so swarms pay for speed with waste. And λ is a key input to models of recursive self-improvement, where Ord notes his values match existing estimates (a default of 0.5 in one model and a median estimate of 0.6 in another).

Ord also describes a large swarm with published figures: OpenAI’s 10,000 agents solved a version of the Navier–Stokes problem in 88 hours, using 300 billion tokens at an estimated $20 million. That run anchors several parameters below.

He leaves two questions open that this report picks up: λ “clearly depends on the kind of task”, and it may change at larger swarm sizes.

## The model: from λ to an affordability threshold

An actor’s effort follows from three quantities: a token budget B, a deadline T, and the tokens r that one agent produces per hour. The budget buys N agents for the whole deadline, and Ord’s relation converts them to single-agent effort.

```latex
N = \frac{B}{rT}, \qquad E = rT \cdot N^{\lambda} = (rT)^{1-\lambda}\, B^{\lambda}
```

If the budget cannot keep even one agent busy for the whole deadline (B < rT), the effort is simply E = B.

**The threshold.** A task that needs effort E\* is within reach when E ≥ E\*. Solving for the budget gives the cheapest way to reach it by a deadline T:

```latex
B^{*}(T) = E^{*\,1/\lambda}\,(rT)^{-(1-\lambda)/\lambda} \quad \text{for } rT < E^{*}, \qquad B^{*}(T) = E^{*} \text{ otherwise}
```

This curve is the affordability threshold. Its slope depends only on λ. At high λ the curve is shallow, so money substitutes for time cheaply. At low λ it is steep, and only patience helps.

**The price of speed.** Finishing k times faster multiplies the compute bill by k^((1−λ)/λ). A 10x speedup costs about 3.0x at λ = 0.68, 5.7x at λ = 0.57 and 12.1x at λ = 0.48.

**Hardware fleets.** An actor who owns or rents chips has a capacity C in tokens per hour, so the budget grows with time: B = C · T. The agent count N = C / r is then fixed, and effort grows in step with the clock.

```latex
E = rT \left(\frac{C}{r}\right)^{\lambda}, \qquad T^{*} = \frac{E^{*}}{r\,(C/r)^{\lambda}}
```

T\* is the time a fleet needs to reach the task. Dollars enter through two prices: a price per million tokens for budget actors, and a rental price per chip-hour for fleets.

**Power.** A fleet is also limited by the power it can draw. With P watts available and w watts per chip, at most P / w chips can run, whatever the budget. That caps capacity and puts a floor on the time to reach any task.

```latex
C_{\max} = \frac{P}{w}\, s, \qquad T^{*}_{\min} = \frac{E^{*}}{r\,(C_{\max}/r)^{\lambda}}
```

Here s is the tokens one chip produces per hour.

**Price forecast.** Everything above holds the token price fixed. Epoch AI measures how fast the dollar cost of reaching a fixed benchmark score falls, a factor g per year. Because that is the cost of the whole run, it covers cheaper tokens and models that need fewer of them together. The model applies it as a falling price per token of reference quality, so an actor with a dollar budget D buys more tokens each year. The wait t\* before that budget reaches the task by deadline T is:

```latex
p(t) = p_{0}\, g^{-t}, \qquad t^{*} = \frac{\ln\left(B^{*}(T)\, p_{0} / D\right)}{\ln g}
```

Here p₀ is today’s price per token. The forecast applies to budget actors only; chip rental prices are held fixed.

## The figure

The figure plots every actor in one space: deadline on the horizontal axis, token budget on the left axis and its dollar cost on the right, all on log scales. It is drawn from the same numbers as the Swarm Task Analyzer, an interactive demo in which every parameter can be changed.

*Chart: A 15.7-billion-token task: five weeks on one rented server, under half an hour for a frontier lab (Model defaults: λ = 0.68, 340,000 tokens per agent-hour, $67 per million tokens, 4,134 tokens per second per chip · figures from the sources listed at the end)*

- **Blue curve and shaded area:** the affordability threshold for the task. Every budget and deadline in the shaded area reaches it.
- **Dashed line:** the budget for exactly one agent working the whole deadline. Below it, an actor cannot keep one agent busy.
- **Circles:** actors estimated from published dollar figures and deadlines.
- **Diamonds:** real swarm runs with published token counts and durations.
- **Squares:** the point where a hardware fleet reaches the task, labeled with the time it takes. Each fleet’s budget grows along its diagonal line.
- **Color:** blue marks reach the task; grey marks do not.

The figure uses the default settings: λ = 0.68 (BrowseComp), a required effort of 15.7 billion tokens, 340,000 tokens per agent per hour, and $67 per million tokens.

## Worked examples

All examples use one reference task: a required effort E\* of 15.7 billion single-agent-equivalent tokens, with λ = 0.68. That E\* is the Navier–Stokes swarm’s own effort if λ = 0.68 held at its scale (30 million tokens per agent × 10,000^0.68), so that run sits exactly on the threshold. In the demo this default follows λ: choosing a different λ moves E\* with it.

The other defaults also come from that run. The rate r is 340,000 tokens per agent per hour (300 billion tokens ÷ 10,000 agents ÷ 88 hours). The price is $67 per million tokens ($20 million ÷ 300 billion).

### Real swarm runs

Two published runs sit at very different scales. The first defines the reference task, so its ratio is 1 by construction; the second falls well short of it.

| Run | Agents | Tokens | Duration | Cost | Effort E | E / E\* |
| --- | --- | --- | --- | --- | --- | --- |
| [OpenAI Navier–Stokes swarm](https://www.tobyord.com/writing/swarm-scaling) | 10,000 | 300 billion | 88 hours | about $20M | 15.7 billion | 1.00 |
| [Anthropic C compiler](https://www.anthropic.com/engineering/building-c-compiler) | 16 | 2.14 billion | about 2 weeks | under $20k | 0.84 billion | 0.053 |

The model’s agent count for the C compiler, from its tokens and duration alone, is 18.7. The real figure was 16.

### Actors estimated from published figures

Each actor pairs a published dollar figure with a published time window. Budgets assume the whole sum is spent on tokens, which is an upper bound. The hobbyist is the exception: $200 is priced as API tokens, and a subscription usually allows more usage than that, so its budget is a lower bound.

| Actor | Budget | Deadline | Tokens bought | E / E\* | Cheapest budget that reaches the task by that deadline |
| --- | --- | --- | --- | --- | --- |
| Hobbyist | $200, one month of a top-tier AI subscription | 1 month | 3.0 million | 0.0002 | $7.47M |
| Ransomware crew | $59,556, the median ransomware payment in 2025 | 5 days, the median ransomware dwell time in 2023 | 889 million | 0.021 | $17.4M |
| All ransomware, 2025 | $820M, all on-chain ransomware payments that year | 1 year | 12.2 trillion | 54 | $2.31M |
| State actor | $2.02B, the largest state-linked crypto theft total reported for 2025 | 122 days, the median dwell time of espionage intrusions | 30.1 trillion | 71 | $3.86M |

The last column shows the deadline at work. The ransomware crew has the shortest window, so the same task costs it $17.4M, more than seven times what a year-long effort would pay.

### Hardware fleets

Fleets use a published throughput of 4,134 tokens per second per chip (Nvidia H200 running Llama 2 70B, MLPerf Inference v5.0), a purchase price of $40,000 per installed chip (the top of the $30,000 to $40,000 range that sources give), a rental price of $4.50 per chip-hour (large providers listed $4.31 to $4.59 in late 2026), and a power draw of 1,275 W per chip (Nvidia’s 10.2 kW maximum for an 8-chip DGX H200 system).

| Fleet | Chips | Power draw | Cost to buy | Agents | Time to reach the task | Rental cost of that run |
| --- | --- | --- | --- | --- | --- | --- |
| One 8-chip server | 8 | 10.2 kW | $320k | 350 | 35.9 days | $31k |
| Example cluster | 1,000 | 1.27 MW | $40M | 43,800 | 32.3 hours | $145k |
| Anthropic, Project Rainier | nearly 500,000 | 638 MW | $20B | 21.9 million | 28.3 minutes | $1.06M |
| xAI, Colossus 1 and 2 | 780,000 | 995 MW | $31.2B | 34.1 million | 20.9 minutes | $1.22M |
| OpenAI, Stargate Abilene | 1,019,000 | 1.30 GW | $40.8B | 44.6 million | 17.5 minutes | $1.33M |

The lab rows count each announced chip as an H200, whatever it really is, and assume the whole fleet works on one task. That second assumption makes them upper bounds on speed; the H200 stand-in could err in either direction.

The rental column reproduces the price of speed. OpenAI’s fleet finishes about 2,960 times faster than the single server and pays 43 times more, which is 2,960^((1−λ)/λ) at λ = 0.68.

The power column shows the physical limit. The lab fleets draw between 0.6 and 1.3 gigawatts, which is the right order of magnitude but high. Epoch AI estimates 824 MW of IT power for Abilene, against 1.30 GW here, probably because its newer chips do more per watt than the H200 assumed. Under a 100 MW limit only about 78,400 chips can run, so no fleet reaches the task in under 100 minutes, however many chips it owns. The per-chip figure excludes cooling overhead.

### Price forecast

Epoch AI’s “The plunging price of thought” tracks the dollar cost of reaching a fixed score on five benchmarks since 2023. On average it falls about 47% per quarter, which is 13x per year. It falls about 75x per year for performance that has just been reached for the first time, and 4.7x per year two years later. The table applies each rate to the two actors that fall short today.

| Actor | Budget | Cost of the task today, by its deadline | Wait at 4.7x per year | Wait at 13x per year | Wait at 75x per year |
| --- | --- | --- | --- | --- | --- |
| Hobbyist | $200 | $7.47M | 6.8 years | 4.1 years | 2.4 years |
| Ransomware crew | $59,556 | $17.4M | 3.7 years | 2.2 years | 1.3 years |

The other two actors already reach the task. The spread between columns is the point: the three rates come from one study, and they move the hobbyist’s date by more than four years. A Navier–Stokes-scale task is newly reached performance, which argues for the fast rate at first and the slow rate later. The model uses one constant rate throughout.

## What the examples suggest

For well-funded actors the binding constraint is the deadline, since budget is ample. A state actor’s 2025 crypto haul and the ransomware economy’s annual revenue both exceed the reference task by more than 50 times. What they pay for is speed, at a rate set by λ.

- **Small actors are far below the line.** A $200 subscription, priced at the API rate, buys about a five-thousandth of the required effort, and a median ransom buys about a fiftieth. Waiting does not close the gap: even with unlimited time, one agent must still produce 15.7 billion tokens, about $1.05M at this price.
- **λ decides who is priced out by a deadline.** At λ = 0.68 a 10x speedup triples the bill. At λ = 0.48 it multiplies it by twelve. Low-λ tasks protect against rushed attackers; high-λ tasks do not.
- **Hardware tokens are about 220 times cheaper.** A rented H200 running Llama 2 70B produces tokens at about $0.30 per million, against $67 for the frontier swarm. Whether those cheaper tokens are worth anything for a hard task is the main open question.
- **Scale buys speed, at a steep price.** A frontier lab’s fleet reaches the task about 3,000 times sooner than one server and pays about 43 times more for it.
- **Power sets a floor that money cannot move.** A site limited to 100 MW cannot reach the task in under 100 minutes at these settings. Past that point more budget buys nothing; only more power or more efficient chips do.
- **Price trends close the gap that waiting cannot.** A longer deadline never gets the hobbyist or the ransomware crew to the task at today’s price. A falling price does: at Epoch AI’s average rate both arrive within about four years, and at its fast rate within about two and a half. Being priced out is a temporary condition.

## Limitations and assumptions

The model’s largest weakness is that the required effort E\* of any real task is unmeasured. The reference task is derived from the Navier–Stokes run under an assumed λ, so every “reaches” verdict depends on a free parameter.

- **Constant λ.** The formula assumes λ does not change with swarm size. Ord’s data covers 1 to 16 agents, and the examples extrapolate to millions.
- **Thin source data.** Ord’s λ values come from interpolating three curves per benchmark on OpenAI’s launch charts.
- **A token is treated as a token.** λ comes from GPT 5.6 Sol, while fleet throughput comes from Llama 2 70B. An open-weight token is not worth a frontier token, so fleet results flatter weaker models.
- **Budgets are upper bounds.** No actor spends its entire revenue on compute. The hobbyist’s is a lower bound, for the reason given above.
- **Input and output tokens are mixed.** The swarm runs’ token counts include input tokens (93% of the C compiler’s total), while fleet throughput counts generated tokens only. Fleet lines and actor points are therefore not in quite the same unit.
- **Dwell time stands in for a deadline.** The time before an intrusion is detected is a proxy chosen for this report.
- **Chip counts are rough.** Lab figures mix chip types, cover only part of each fleet, and include one unaudited company claim and one third-party estimate.
- **No plateau.** A single agent’s performance eventually flattens, and a swarm’s ceiling may be higher. The model ignores both.
- **The forecast extrapolates a short trend.** Epoch AI’s rates rest on barely three years of noisy benchmark data, and its authors say the figures should not be read as exact. Benchmark scores may improve faster than real-world usefulness. A small error in the yearly rate compounds into orders of magnitude within a few years, and the forecast leaves chip rental prices and actors’ budgets unchanged.

## Proposed next steps

The most valuable next measurement is λ itself, across more tasks and at larger scale, because every result above scales with it.

1. **Measure λ by task category.** Run swarms of 1, 4, 16 and 64 agents at matched tokens per agent on tasks that differ in how cleanly they decompose, how cheaply partial results can be checked, and how much shared context agents need. Include security and AI R&D tasks.
2. **Test whether λ holds beyond 16 agents.** The frontier-lab results rest entirely on this extrapolation.
3. **Separate the task from the scaffolding.** Cursor reports that under its first locking design, twenty agents slowed to the throughput of two or three. Anthropic’s compiler team found that 16 agents “didn’t help” while each was stuck solving the same task. Both show orchestration moving λ.
4. **Estimate E\* for specific tasks.** Token counts from completed agent runs on defined tasks would replace the free parameter with data.
5. **Quality-adjust tokens across models.** Rerunning the same task on open-weight models would show how many of their tokens equal one frontier token. The calculator has a token-quality multiplier for fleets, set to 1 until such a figure exists.
6. **Track effort for security-relevant tasks as an ongoing study.** For tasks a threat model cares about, such as running a botnet of a given capability or developing a new type of malware, record the average tokens agents need to complete them in sandboxed evaluations, and repeat as models change. Published cyber evaluations and capture-the-flag suites are the starting point. Each figure becomes a required effort the calculator can load.

## Sources and acknowledgments

Opened directly for this report:

- [Toby Ord, “Swarm Scaling”](https://www.tobyord.com/writing/swarm-scaling), 21 September 2026: λ values, the Navier–Stokes swarm figures, and the scaling relations.
- [Anthropic, “Building a C compiler with parallel Claudes”](https://www.anthropic.com/engineering/building-c-compiler): 16 agents, two weeks, 2 billion input and 140 million output tokens, under $20,000.
- [Cursor, “Scaling long-running autonomous coding”](https://cursor.com/blog/scaling-agents): the locking bottleneck.

Checked against these pages on 19 December 2026:

- Ransomware payments in 2025, total ($820 million) and median ($59,556): [Chainalysis, 2026 Crypto Crime Report, ransomware](https://www.chainalysis.com/blog/crypto-ransomware-2026/).
- State-linked crypto theft in 2025 (at least $2.02 billion): [Chainalysis, 2026 Crypto Crime Report, stolen funds](https://www.chainalysis.com/blog/crypto-hacking-stolen-funds-2026/).
- Dwell times: [Mandiant M-Trends 2026](https://cloud.google.com/blog/topics/threat-intelligence/m-trends-2026) (122 days for espionage intrusions), and [TechTarget on M-Trends 2024](https://www.techtarget.com/cybersecurity/news/366581738/Mandiant-Attacker-dwell-time-down-ransomware-up-in-2023) (ransomware dwell time of five days in 2023).
- H200 throughput: [Nvidia on MLPerf Inference v5.0](https://developer.nvidia.com/blog/nvidia-blackwell-delivers-massive-performance-leaps-in-mlperf-inference-v5-0) (33,072 tokens per second on eight H200s, server mode).
- H200 purchase and rental prices: [Modal](https://modal.com/blog/nvidia-h200-price-article) (about $30,000 per chip, about $300,000 for an 8-chip system), [Jarvislabs](https://jarvislabs.ai/blog/h200-price) ($30,000 to $40,000 to buy; $3.82 to $10.60 per chip-hour to rent).
- H200 system power: [Nvidia DGX H100/H200 user guide](https://docs.nvidia.com/dgx/dgxh100-user-guide/introduction-to-dgxh100.html) (10.2 kW maximum).
- Lab chip counts: [AWS on Project Rainier](https://www.aboutamazon.com/news/aws/aws-project-rainier-ai-trainium-chips-compute-cluster) (“nearly half a million” Trainium2 chips), [Tom’s Hardware on Colossus](https://www.tomshardware.com/tech-industry/data-centers/elon-musks-spacexai-to-add-another-660-000-ai-gpus-this-year-nearing-a-total-of-1-44-million-in-operation-firm-is-building-1-2-gigawatt-power-plant-to-bring-systems-fully-online) (230,000 GPUs at Colossus 1 and 550,000 at Colossus 2), [Epoch AI on Stargate Abilene](https://epoch.ai/data/ai-data-centers/directory/openai-stargate-abilene) (1,019k H100-equivalents, 824 MW of IT power).

Read on 23 December 2026, for the price forecast:

- Price trend: [Epoch AI, “The plunging price of thought”](https://epoch.ai/publications/the-plunging-price-of-thought), 22 September 2026 (47% per quarter or 13x per year on average; 75x per year for newly reached performance; 4.7x per year two years later).

The $200 subscription is the top monthly tier on Claude’s pricing page (claude.com/pricing).

**Acknowledgments.** The research question and the threat-model framing are the author’s. Claude (Anthropic) derived the formulas, built the interactive demo and looked up the sources, in conversation with the author.
