# Where Scarcity Moves

## An investment framework for the AI buildout

Most AI investment theses begin too close to the surface.

AI needs more chips. Data centers need more power. Cloud demand will grow. Software will become more productive. All of these statements can be true and still lead to mediocre investments.

A technological truth is not yet an investment thesis.

If everyone already knows that AI needs more accelerators, Nvidia can still be priced for an outcome that is difficult to exceed. If everyone knows that data centers need electricity, a utility can still earn only a regulated return on the capital it deploys. If AI makes professional software more useful, the incumbent can still lose economic power if somebody else takes over the user relationship.

The question I care about is therefore not simply:

> Who benefits from AI?

It is:

> **What does AI make scarce next, who controls that scarcity, how long can it last, how much of the resulting value can the supplier actually keep, and how much of that future is already reflected in the price?**

My basic claim is that AI does not abolish scarcity. It moves it.

As intelligence, code, research, text, design and analysis become cheaper to produce, scarcity shifts toward the things that this new abundance requires in order to become useful: compute, networking, electricity, trusted data, permissions, integration, verification, physical infrastructure and eventually the ability to let AI act safely inside real institutions.

The five thesis families I use are different ways of looking at that movement:

**Scarce-Core Expansion Machines**

**Catch-up Giants**

**Bottleneck Asymmetry**

**Deep / Railway Bottlenecks**

**Bottleneck Migration / Next-Bottleneck Investing**

They are not five separate sectors. They are five recurring economic structures inside the same system.

The more important part is what follows from them.

If the framework is useful, it should not merely explain why a company is attractive after the fact. It should generate predictions about where demand will rise, how supply will respond, where margins will be attacked, and which constraint becomes visible after the current one is relieved.

That is the purpose of this essay.

---

## 1. AI makes some things abundant and their complements more valuable

AI is making a growing set of activities cheaper.

Coding becomes cheaper.

Research becomes cheaper.

Text production becomes cheaper.

Analysis becomes cheaper.

Parts of design, support, planning and knowledge work become cheaper.

It is tempting to stop there and conclude that lower unit costs mean lower resource demand.

That does not necessarily follow.

If the cost of performing one AI task falls sharply, many tasks that were previously uneconomic become worth doing. A company does not have to use the same amount of AI more cheaply. It can use far more AI.

The relevant quantity is therefore not simply the cost per task. It is:

**cost per task × number of tasks performed**

If inference becomes five times cheaper and usage expands twenty times, total demand still rises substantially.

This is the first broad forecast in the framework:

> **AI efficiency can increase total infrastructure demand by making far more uses economically viable.**

The same logic applies outside compute.

When software becomes cheaper to create, more software gets created. More software increases the need for testing, security, integration, maintenance and deployment.

When analysis becomes cheap, analysis itself becomes less scarce. The scarce things move toward the inputs that cannot be fabricated: the real account balance, the actual inventory level, the binding contract, the access rights of an employee, the current tax rule, the patient's real medical record, the real state of a production process.

Cheap intelligence raises the relative value of reality.

That principle is the starting point for the rest of the framework.

---

## 2. The bottleneck cycle

A bottleneck is not a permanent object.

It appears because demand reaches a layer that cannot expand quickly enough. That layer becomes scarce. Scarcity produces pricing power. Pricing power attracts capital and creates incentives for substitution. Customers begin trying to eliminate the dependency. Suppliers expand capacity. Technology improves. Eventually the original constraint becomes less binding.

But relieving the constraint allows the larger system to expand again.

That expansion then pushes against something else.

The cycle is roughly:

**abundance → complementary scarcity → pricing power → capacity response → substitution or vertical integration → easing → system expansion → next bottleneck**

AI accelerators are the obvious example.

Demand for compute rises rapidly. Nvidia becomes a central constraint and earns extraordinary economics.

Those economics are exactly why its largest customers have such a strong incentive to reduce dependence on it.

Google builds TPUs.

Amazon builds Trainium.

Microsoft develops its own accelerators.

Meta invests in custom silicon.

At the same time, Nvidia expands supply and keeps improving performance per watt.

The current bottleneck is therefore partly financing its own weakening.

That does not imply that Nvidia disappears. It means that an investor has to ask one additional question:

> **If accelerator scarcity becomes less binding, what becomes binding next?**

Maybe networking.

If networking capacity expands, perhaps optics.

If compute, networking and optics all scale, perhaps power distribution and cooling.

If the data center itself is solved, perhaps grid connection.

If grid connection is solved, perhaps generation and transmission.

The best bottleneck investment is not necessarily the bottleneck with the most obvious scarcity today. It may be the layer that the current investment wave is about to make scarce.

---

## 3. Not every bottleneck can be attacked equally

There is another reason bottlenecks have different lifespans.

Customers respond differently depending on how easy the function is to internalize.

The more rent a supplier earns, the more strategic the dependency becomes and the larger the customer, the stronger the incentive to build an alternative.

But the ability to do so depends on the nature of the layer.

Software can often be replicated comparatively quickly.

Models can be trained by sufficiently capable and well-funded competitors.

Chip design is harder, but hyperscalers can still attempt it.

Optical systems and cooling equipment are harder again.

Leading-edge foundry capacity is much more difficult.

A transmission network is slower still.

EUV lithography is at the extreme end of the spectrum.

This creates what I think of as a **vertical-integration frontier**.

Above the frontier, customers may eventually build around a supplier.

Below it, customers may desperately want to remove the dependency and still be unable to do so economically.

That distinction matters enormously.

A supplier whose entire thesis depends on customers remaining forever incapable of reproducing a relatively simple software function is fragile.

A supplier whose customers would love to replace it but would need ten or twenty years of accumulated engineering, suppliers, qualification cycles and physical infrastructure to do so is a different kind of asset.

The deeper the bottleneck, the more carefully supply has to be modeled.

---

# Thesis 1: Scarce-Core Expansion Machines

## 4. The scarce core

A scarce-core company begins with something a better foundation model cannot simply recreate.

That scarce core might be:

an enterprise system of record,

proprietary professional data,

regulatorily validated information,

historically accumulated workflows,

transaction networks,

clearing infrastructure,

identity,

permissions,

audit history,

provenance,

or another deeply embedded operational state.

The key idea is not that AI creates the core.

The core already exists.

AI expands the number of valuable things that can be done with it.

SAP is a simple example.

A model can analyze an invoice. It does not automatically know whether that invoice was actually paid.

It can write a procurement recommendation. It does not automatically know which purchase order was approved.

It can produce a supply-chain analysis. It does not automatically possess the real inventory level, production status, contracts, user permissions and approval state of the company.

The more AI moves from answering questions to taking actions, the more important this distinction becomes.

A plausible expansion path for a system like SAP is:

**ERP → enterprise data → analytics → AI → agents → automated execution**

The scarce part is not the language generation. It is the verified state on which the action depends.

This creates a demand forecast.

If AI agents become more deeply embedded in organizations, demand should rise for systems that hold real and current state: financial records, inventory, contracts, medical records, permissions, tax rules, regulatory data and transaction history.

The model can be replaceable.

The state cannot be invented.

---

## 5. The interface problem

A scarce core can remain technically indispensable and still lose economic power.

Suppose a legal agent built by Anthropic uses RELX data in the background.

RELX remains important.

But the lawyer spends the day inside Claude.

Anthropic now owns the interaction, the usage data, the distribution and perhaps the ability to bundle additional services.

RELX can become a critical input without capturing the majority of the incremental economic value.

The same problem exists for SAP.

An enterprise agent from Microsoft could depend on SAP for state while Microsoft owns the user's interface and the agent layer.

This is why scarce-core analysis has to separate three questions.

First, does the core remain necessary?

Second, who owns the interface through which the user actually works?

Third, who can charge for the incremental value created by AI?

The real scarce-core thesis is therefore not:

> Proprietary data means the incumbent wins.

It is:

> **Can the incumbent extend the scarce core upward into decisions, workflows and execution before another company captures the interface?**

That is a much harder test.

It is also why companies such as SAP, RELX and Wolters Kluwer are interesting for reasons that are easy to misunderstand. Their core assets can become more useful in an AI world while their economic position still weakens if they are pushed into the role of background suppliers.

The investment question is about capture, not relevance.

---

## 6. The software-side scarcity sequence

The same logic implies a broader sequence.

As model quality improves and good models become more widely available, generic intelligence becomes less scarce.

That raises the relative value of trusted state.

Once agents start using that state, permissions become more important.

Once agents are permitted to act, workflows become more important.

Once actions carry real economic consequences, security, logging, verification and control become more important.

A plausible software-side migration therefore looks like:

**models → trusted data → current state → permissions → workflows → execution → security and trust**

This is not a prediction that every layer becomes a standalone market.

Some of these functions may be absorbed by existing platforms.

That distinction matters.

The strongest investment opportunity would exist where the function becomes necessary and the supplier can own a durable control point rather than merely adding another feature.

The question I would ask of Microsoft, ServiceNow, Palantir, Cisco, Okta, Cloudflare or Palo Alto is not whether they have an AI product.

It is:

> **Will an economically important AI action have to pass through their system?**

That is the difference between useful software and infrastructure.

---

# Thesis 2: Catch-up Giants

## 7. Why being behind can be valuable

The second thesis starts from the opposite direction.

Instead of looking for the market leader, look for a large incumbent with an existing economic base that is behind in a new paradigm but can plausibly catch up.

A small current position can create a large growth surface.

Microsoft does not need to double Azure's relevance to remain important. It is already enormous.

A smaller cloud player can create much larger incremental value relative to its current business if it moves from peripheral to strategically relevant.

Oracle is the clearest example.

The attraction is not simply that cloud demand grows.

It is that Oracle begins with databases, enterprise data, applications, long-standing customer relationships and mission-critical workloads. If its infrastructure position expands, those layers can reinforce one another.

A successful path would not end at renting GPUs.

It could look more like:

**database → cloud infrastructure → data → applications → agents → enterprise execution**

That combines catch-up with scarce-core expansion.

---

## 8. Catch-up is not free

The obvious danger is capital.

A company can win enormous demand and still destroy shareholder value if serving that demand requires even more capital than the resulting cash flow is worth.

This is especially important in AI infrastructure.

Data centers require land, buildings, chips, networking, power, cooling and financing.

The correct chain is not:

**demand → revenue**

It is:

**demand → capital → capacity → utilization → revenue → margin → cash flow → return on capital**

Every link matters.

This gives a much better way to evaluate a catch-up story.

The question is not:

> How much can this company invest?

It is:

> **How much additional economic position is created per additional dollar that must be invested?**

A capital-light catch-up can be more attractive than a much larger catch-up that requires a balance sheet to be transformed.

SAP and Oracle illustrate the contrast.

Oracle can have enormous infrastructure upside, but the physical buildout is expensive.

SAP's catch-up surface in data, AI and agents may be smaller, but additional software adoption does not require a new data-center complex for every customer.

The difference is capital efficiency.

---

# Thesis 3: Bottleneck Asymmetry

## 9. A small cost can solve a huge problem

Some of the best suppliers do not command a large share of their customer's cost base.

Their power comes from the fact that they solve a problem whose value is far larger than the price of the product.

The structure is:

**value of the customer problem solved >> cost of the supplier input**

Cadence is a useful example.

A leading-edge chip program can involve enormous development cost and opportunity cost.

A tape-out error can delay a product by months.

A poor design can damage an entire generation.

If design software reduces verification risk or saves a small percentage of engineering time, the economic value to the customer can be many times the software price.

That is a different source of pricing power from simple physical scarcity.

---

## 10. Custom silicon can increase EDA demand

This creates one of the more interesting second-order forecasts in the framework.

The large AI customers want to reduce dependence on Nvidia.

They therefore design more of their own accelerators.

At first glance, that looks like a negative development for suppliers around the existing GPU ecosystem.

But more custom silicon means:

more chip designs,

more verification,

more chiplets,

more advanced packaging,

more power analysis,

more thermal analysis,

more system complexity.

The attempt to solve the GPU bottleneck can therefore increase demand for Cadence and Synopsys.

This is a general pattern:

> **Solving one bottleneck can enlarge the market for another supplier.**

Synopsys extends the same idea beyond pure chip design.

As systems become more complicated, engineering moves from optimizing an isolated chip toward optimizing chip, package, interconnect, power, thermal behavior, mechanical behavior and the complete system together.

That expands the surface on which design and simulation software can create value.

The relevant forecast is not merely "more chips."

It is **more designs and more complexity per design**.

---

## 11. Broadcom and profitable verticalization

Broadcom illustrates another version of the same structure.

Hyperscalers want custom accelerators.

They may call these "their own chips," but owning the architecture does not imply reproducing every specialized engineering layer internally.

A company can verticalize while still relying on a supplier such as Broadcom.

That creates a counterintuitive chain:

**Nvidia bottleneck → hyperscaler custom silicon → more custom-accelerator opportunity for Broadcom**

Then the cluster grows.

More accelerators require more communication between accelerators.

That creates:

**more custom compute → larger clusters → more networking demand**

Broadcom can participate in both steps.

This is an unusually attractive structure because the supplier can benefit from the customer's attempt to escape another supplier's power.

The broader lesson is that vertical integration is not automatically bearish for every supplier.

Sometimes it transfers demand from one layer to another.

---

# Thesis 4: Deep / Railway Bottlenecks

## 12. What cannot be reproduced quickly

The fourth thesis asks a different question:

> **Which layers can even the largest customers not reproduce quickly by throwing more money at the problem?**

TSMC is the cleanest industrial example.

A hyperscaler can design its own chip and reduce dependence on Nvidia.

But the chip still needs to be manufactured.

If Google TPUs, Amazon Trainium, Microsoft Maia and other custom accelerators proliferate, value can move from an upstream design bottleneck toward the foundry layer.

Vertical integration at one level can increase dependence at a deeper level.

ASML is an even more extreme version.

The customer cannot simply decide that lithography margins are too high and build a credible EUV competitor next year.

The relevant assets are not only patents.

They include decades of accumulated engineering, supplier relationships, manufacturing experience, customer qualification and learning.

This is what makes a bottleneck deep.

---

## 13. Railways and history

The railway analogy is useful because the valuable thing is not simply the steel.

A railway controls a path that took land, rights-of-way, permits, capital and time to assemble.

Replicating it often requires repeating history.

The same logic applies to certain layers of the AI economy.

Leading-edge foundries.

Extreme lithography.

Some semiconductor equipment and materials.

Existing transmission systems.

Already-connected generation.

Permitted grid infrastructure.

The more an asset depends on accumulated history rather than a downloadable design, the harder it is to attack with capital alone.

This is why I separate deep bottlenecks from merely scarce products.

---

## 14. Scarcity is not enough: depth, duration and capture

A deep bottleneck is not automatically a good investment.

It needs three things:

**depth × duration × economic capture**

Depth asks how hard the asset is to reproduce.

Duration asks how long the scarcity can last.

Capture asks how much of that scarcity the company is allowed or able to turn into profits.

Electric grids show why the third factor matters.

A transmission network can be extraordinarily hard to reproduce. But a regulated utility may be limited in the return it can earn.

A power producer with already-connected generation may have more direct exposure to scarcity through market prices or long-term contracts, but it also carries different risks.

This is why a physically deeper bottleneck can produce weaker shareholder economics than a less physically scarce software supplier.

The investment is not the bottleneck itself.

The investment is the ability to monetize the bottleneck.

---

# Thesis 5: Bottleneck Migration

## 15. The physical sequence

The fifth thesis is the dynamic version of all the others.

Instead of asking what is scarce now, ask what the current investment wave will make scarce next.

The physical AI buildout already suggests a sequence.

First, accelerators become scarce.

Capacity expands and customers develop alternatives.

Then clusters grow.

Larger clusters increase networking requirements.

Networking expands.

Higher bandwidth increases demand for optical interconnect.

Compute density continues to rise.

Power density and cooling become harder.

Electrical distribution inside the data center becomes more complex.

That gets built.

Then the limiting question moves outside the building:

Can the site actually receive enough power?

Grid connections, transformers and transmission become binding.

If enough sites connect, the next issue becomes total available generation.

The sequence can be summarized as:

**accelerators → networking → optics → data-center power → cooling → grid connection → transmission → generation**

It will not occur identically in every geography and every year.

But the causal structure is what matters.

Each solved constraint allows more of the system to be built, which increases demand for the next layer.

---

## 16. What I would expect to see if this sequence is right

A useful framework should generate observable consequences.

If networking is becoming the next constraint, networking orders and backlog should accelerate after accelerator capacity expands.

If power density is becoming more binding, electrical equipment suppliers should see rising demand before utilities necessarily see the full load.

If grid connection becomes the next constraint, developers should increasingly cite interconnection delays rather than GPU availability as the reason projects cannot come online.

If transmission becomes the limiting layer, the value of already-connected sites and existing rights-of-way should rise.

If generation becomes binding, long-duration contracts for reliable power should become more important.

The point is not to predict one exact date.

It is to know what evidence should appear as the bottleneck moves.

---

## 17. The software sequence

A parallel migration should occur in software.

As model capability becomes widespread, the model itself becomes a less unique source of advantage.

Then trusted data becomes more valuable.

Once agents use trusted data, the actual state of systems matters more.

Once agents can act, permissions matter more.

Once they execute work, workflow access matters more.

Once they control real processes, security and auditability matter more.

So the software-side sequence is:

**model capability → trusted data → state → permissions → workflows → execution → security and trust**

This is one of the parts of the framework I think is easiest to underestimate because the physical buildout is more visible.

A transformer backlog can be photographed.

The scarcity of reliable enterprise state is less visible.

But an agent cannot safely execute a transaction on the basis of a plausible guess.

The more economically important the action, the more valuable verified state, permission and audit become.

---

## 18. Demand quality

One of the easiest mistakes in AI infrastructure is to confuse stated demand with realized demand.

Demand exists on a ladder.

At the weak end there is interest.

Then an inquiry.

Then a place in a queue.

Then a letter of intent.

Then a contract.

Then perhaps a take-or-pay structure.

Then financing.

Then construction.

Then energization.

Then actual utilization.

These are not equivalent.

A data-center developer can submit interconnection requests in several regions simultaneously. A utility can therefore report an enormous pipeline without all of it ever becoming real load.

A cloud company can sign a large commitment that still requires years of capital before it becomes profitable revenue.

The quality of demand matters as much as the amount.

For every infrastructure thesis I want to know where demand sits on this ladder.

The farther it is from actual utilization, the greater the risk of ghost demand.

---

## 19. Supply response

The same discipline has to be applied to supply.

The AI buildout creates not only enormous demand but enormous supply responses.

Cloud providers build data centers.

Chip companies expand production.

Networking suppliers add capacity.

Utilities invest in transmission.

Energy developers build generation.

The investment case therefore depends on two moving curves:

**How fast does demand rise?**

and

**How fast can supply respond?**

A market with 30 percent demand growth can still become unattractive if supply grows 50 percent.

A market with 8 percent demand growth can become extremely tight if new capacity takes ten years to permit and build.

This is why "AI demand is huge" is never enough.

The relevant question is:

> **Does demand outrun supply for long enough, and can the supplier capture the resulting scarcity?**

---

## 20. Capital conversion

There is another place where a correct demand forecast can fail as an investment.

Capital.

A company might create fifty billion dollars of future revenue and still destroy value if it requires one hundred billion dollars of poorly returning capital to get there.

For capital-intensive companies I separate three layers.

The first is the existing productive base: capital already deployed and generating returns.

The second is capital at risk: money already invested in assets whose utilization and economics are not yet proven.

The third is the future capital frontier: the additional spending required before the bullish revenue scenario can even exist.

This matters because analysts often model the revenue endpoint without modeling the path that has to be financed.

The right question is not simply:

> How large can revenue become?

It is:

> **What return does the incremental capital earn on the way there?**

That is especially important for clouds, data centers, semiconductor fabs, grids and power generation.

---

## 21. No dead ends

A temporary bottleneck can be a good trade and still be a poor long-term compounder.

After every successful thesis I therefore ask:

> **And then?**

If Broadcom benefits from custom accelerators, what comes next?

Networking.

Perhaps infrastructure software.

If Cadence benefits from more chip design, what comes next?

Advanced packaging.

System analysis.

AI-assisted engineering.

If Eaton benefits from data-center power density, what comes next?

Thermal systems.

Grid-to-chip architecture.

More complete electrical systems.

If SAP benefits because AI needs enterprise state, what comes next?

Agents.

Automation.

Transactions.

The best companies do not merely sit on one temporary shortage.

They use the shortage as an entry point into a larger surface.

This is the difference between a temporary bottleneck and an expansion machine.

---

## 22. Hybrid companies

This is why the most interesting companies often fit several thesis families at once.

Broadcom combines bottleneck asymmetry, migration and customer verticalization.

Cadence combines a scarce design core with rising system complexity.

Synopsys combines the same structure with a wider engineering stack.

Oracle combines catch-up with an existing enterprise-data core.

SAP combines a scarce core with a relatively capital-light catch-up path in AI and agents.

TSMC combines a deep bottleneck with the possibility of benefiting from the migration toward custom silicon.

Eaton combines next-bottleneck exposure with a wider expansion surface in power architecture.

Hybrid structures reduce the risk that one single mechanism has to carry the entire thesis.

---

## 23. Expectations are part of the asset

Even a perfect industrial forecast is not enough.

A great company can be a bad investment if the price already assumes a nearly perfect future.

I therefore separate two questions.

What do I believe about the business?

What does the price already imply?

This is where expectation gap matters.

The business can be better than the market expects.

But a second variable matters too: expectation fragility.

How much perfection is required for the current valuation to hold?

A company can have a positive long-term story and still be fragile if the valuation tolerates almost no disappointment.

Another company can grow more slowly but require much less to justify its price.

The burden of proof is different.

This is also why a drawdown is not automatically a buying signal.

A stock can fall 40 percent while the expected long-term value falls 60 percent.

The relevant question is:

> **Did the price decline more than the shareholder-adjusted value of the business declined?**

Only then has the opportunity necessarily improved.

---

## 24. Price history as expectation archaeology

I use price history less as a momentum signal than as a way to reconstruct how expectations evolved.

One useful method is to examine a sequence of rolling three-month periods.

The point is not to create a mechanical trading rule.

It is to identify states such as:

the thesis was never recognized,

the thesis was recognized early,

the thesis was recognized late,

there was a hype cycle followed by a reset,

or fundamentals accelerated without an equivalent re-rating.

The last state is especially interesting.

If earnings, backlog, cash flow and guidance improve while the share price stagnates or declines, something has to explain the divergence.

Maybe the market understands a risk that I do not.

Maybe the market is wrong.

The chart does not answer the question.

It tells me where to investigate.

---

## 25. Thesis correlation

Ticker diversification can be fake diversification.

Three companies in different industries can still depend on the same underlying assumption.

SAP, RELX and Wolters Kluwer are a good example.

They can all depend, in different ways, on the same belief:

> Foundation models will not capture so much of the user interface and workflow that the economic value of existing trusted-data and system-of-record assets collapses.

If that assumption fails, all three can be hit at the same time.

The portfolio should therefore be analyzed on three levels:

**ticker exposure → thesis-family exposure → portfolio-level structural exposure**

Historical price correlation can miss this entirely.

Two stocks may look uncorrelated until a structural shock attacks the assumption they share.

This matters for position sizing.

A portfolio of ten AI names can still be one large bet.

---

## 26. What would falsify the framework?

A framework that cannot fail is not useful.

Several developments would weaken these theses.

The physical-demand thesis weakens if efficiency improvements outpace usage growth so strongly that total compute and power demand flatten.

The bottleneck-migration thesis weakens if supply can expand much faster than expected and apparent shortages turn into overcapacity.

The deep-bottleneck thesis weakens if customers or states replicate key capabilities more quickly than historical learning curves suggest.

The scarce-core thesis weakens if foundation-model providers capture the interface and reduce existing data and workflow owners to low-margin input suppliers.

The agent-control thesis weakens if AI remains mostly assistive and humans continue approving every economically meaningful action.

The power thesis weakens if data-center projects are delayed, cancelled or made dramatically more efficient.

And the entire investment framework becomes less valuable if markets begin pricing these second- and third-order effects correctly years in advance.

A correct forecast does not create alpha when everybody already owns it.

---

## 27. What would confirm it?

The strongest confirmation would not be one company reporting a good quarter.

It would be a pattern across layers.

Accelerator supply expands and networking orders accelerate.

Networking expands and optical demand rises.

Rack density rises and electrical infrastructure becomes a larger share of data-center spending.

Projects increasingly wait for grid access rather than chips.

Long-term power contracts become more valuable.

At the same time, on the software side, agents become more capable and organizations spend more on trusted state, permissions, workflow integration, security and audit.

The framework becomes much stronger if these transitions appear in sequence.

That would suggest that scarcity is actually migrating through the system rather than merely moving around in a story.

---

## 28. The two chains

The physical side of the framework can be compressed into one chain:

**cheaper and better AI → more usage → more compute → larger clusters → more networking → more optics → higher power density → more electrical infrastructure → more grid connections → more transmission → more generation**

The software side can be compressed into another:

**better and cheaper models → less scarcity in generic intelligence → more value in trusted data → more value in current state → more value in permissions → more AI inside workflows → more autonomous execution → more need for security, audit and trust**

Around both chains runs the same economic cycle:

**scarcity → high returns → investment and vertical integration → supply response → easing → larger system → new scarcity**

Value therefore moves.

The point of the framework is to model that movement before it becomes the obvious narrative.

---

## 29. The actual investment problem

In the end, the number of questions that matter is fairly small.

What problem becomes larger because of AI?

Why should demand for the solution grow?

How quickly can supply respond?

Why is this particular company difficult to bypass?

Can the customer build the function internally?

How much of the economic surplus can the company keep?

How much capital has to be invested to earn it?

How real is the reported demand?

What happens after the current bottleneck is relieved?

Can the company expand into the next one?

What common assumption does this position share with the rest of the portfolio?

And what future is already embedded in the stock price?

That is the investment process.

It is not a strategy of buying anything associated with AI.

It is not a strategy of always owning the most impressive model or the most obvious current winner.

It is an attempt to understand where scarcity is moving.

The best AI investment may ultimately sit far away from the place where intelligence itself is produced.

It may sit where the economy discovers that, after making intelligence abundant, it has suddenly become short of something else.
