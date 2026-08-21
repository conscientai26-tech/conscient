# Conscient: A Persistent Information State

Conscient should not be thought of as a feed with memory attached to it. The more useful way to think about it is as a system that keeps a structured state of what the user is trying to understand, and then uses that state across feed, chat, graph, voice and research.

The problem with normal feeds is obvious: they show isolated pieces of content. The problem with normal chatbots is similar: they give isolated answers. Even when the individual pieces are good, the user still has to do most of the work of connecting them into a coherent model.

Conscient should make that accumulation explicit.

When a user researches a topic, the system should not only save the conversation. It should extract the parts that matter: events, claims, evidence, entities, open questions, causal links, contradictions, decisions, uncertainties and changes in state. Over time, these pieces should form a persistent representation of what the user already knows, what is still unclear, what they currently believe and what would actually change their view.

That means the user does not have to start from zero every time.

## From conversation to framework

A conversation might start with one event and quickly become much larger.

A user asks about Iran. That leads to the Strait of Hormuz, sanctions, regional power, Israel, US strategic interests, technology, capital flows and possible second-order effects. In a normal chatbot, that entire path ends up buried inside a transcript.

Conscient should preserve the useful structure of that path.

The user could return weeks later and see the framework instead of rereading the whole conversation. The system would know which claims were central, which ones were uncertain, what evidence supported them, what questions were left open and which later events changed the picture.

This is why the Graph section should contain more than one kind of graph.

### Semantic Graph

The semantic graph answers a simple question: **what does the system currently understand, and how does it fit together?**

It reorganizes information by meaning rather than by the order in which it was discovered.

Nodes might represent entities, events, claims, evidence, hypotheses, questions, decisions, concepts or projects. Relationships might represent causes, supports, contradicts, updates, depends on, answers or affects.

The point is not to make a visually impressive network. The graph should capture the structure that is actually useful for reasoning.

### Research Trail

A second view should preserve something different: **how did we get here?**

That can be a simple line made from expandable summaries:

Initial event → first question → new connection → follow-up question → counterargument → revised conclusion.

Each point can open in layers. At the top, one sentence. Below that, a fuller explanation. Then evidence, numbers and arguments. At the deepest level, the original conversation and sources.

The semantic graph and the research trail solve different problems. One preserves structure. The other preserves the path of reasoning.

### State Timeline

A later view could show how the user's understanding changed over time.

For example:

January: Hypothesis A looks strong.

March: New evidence weakens one assumption behind A.

April: A is revised.

August: A later event falsifies the remaining assumption.

This would make it possible to inspect not just what the user thinks now, but how that view evolved and why.

## Conscient should help build the framework

The user should not need to know every useful question in advance.

After an event or answer, Conscient can suggest questions that open different dimensions of the topic:

- What caused this?
- What are the second-order effects?
- What is the strongest counterargument?
- Which historical comparison matters?
- Who benefits and who loses?
- Which assumption is doing most of the work?
- What would falsify this interpretation?
- What larger system does this change?

The point is not to turn every topic into a rigid template. The point is to help the user move from isolated information toward an actual framework.

The loop becomes:

**Event → guided questions → deeper conversation → structured framework → graph → persistent understanding**

And that state should make the next interaction better.

## A feed that optimizes information value, not attention

The feed is where the rest of the architecture becomes useful.

Most feeds ask some version of: **what is this person likely to click, watch or engage with?**

Conscient should ask: **what is the most useful next piece of information for this person's current model of the world?**

Those are very different objectives.

A long, well-written article can have almost no value if it repeats what the user already knows. A two-sentence update from a primary source can have enormous value if it contradicts an important claim, resolves an open question or changes an event the user is actively tracking.

So the ranking system should care about things like source quality, information density, novelty, redundancy, personal relevance, evidence value, state change, unresolved questions, counterevidence and cognitive cost.

The basic pipeline could look like this:

**Internet sources → quality filtering → deduplication → Event Object → state-change detection → personal relevance → feed**

Ten articles about the same event should not automatically become ten cards. They should update the same Event Object. A new card appears when something actually changes, stronger evidence arrives, an important claim is contradicted, or the consequences for the user become different.

That is a much more useful definition of personalization.

A primitive system learns: "this user is interested in Iran."

Conscient should be able to learn something closer to: "this user repeatedly cares about how war, alliances, regulation, capital, energy and security affect technological development."

That deeper pattern can connect apparently unrelated events.

## The user has a knowledge state too

The system also needs a model of the user's own epistemic state.

It matters whether the user has already seen a claim, probably understands a concept, is uncertain about an assumption, follows an event, has asked a question before, ignored a topic repeatedly or lacks a prerequisite needed to understand something else.

This lets Conscient distinguish between information that is globally new and information that is new **for this person**.

That distinction is important. A feed should not waste attention explaining what the user already understands, and it should not assume understanding just because a topic appeared once in a chat.

## AI as supervisor

The expensive model does not have to reason deeply over every possible piece of content forever.

A cheaper filtering and ranking system can handle much of the continuous selection. The AI can act as a supervisor over that system.

It watches long-run interaction patterns: what the user opens, ignores, saves, investigates, rejects, returns to or acts on. Those interactions become evidence about what the user actually finds useful.

The AI can then refine the user's framework and adjust the cheaper ranking layer beneath it.

The loop is:

**Interaction → evidence about the user → persistent model → AI evaluation → ranking adjustment → better selection → new interaction**

This is useful for product quality, but it also matters economically. Better knowledge of the user should allow the system to reject more irrelevant information before expensive inference is needed.

Better state can therefore lead to better filtering, fewer unnecessary model calls and lower token cost.

## One state, several interfaces

The same underlying state should not be trapped inside one interface.

A user may want the same knowledge as a feed in the morning, a graph while researching, a chat while asking questions and a spoken briefing while commuting.

Deep Voice is a good example.

The user could ask Conscient to explain a relevant part of the graph as a long-form spoken briefing. Halfway through, the user interrupts with a question. The AI explores that branch, answers it, updates the state if something new was learned, remembers where the original explanation stopped and then continues.

So the flow becomes:

**Graph → spoken explanation → interruption → local exploration → state update → return to the original path**

That makes previously awkward time useful for knowledge work. A commute does not have to be dead time just because the user cannot read, type or keep switching between documents.

The same state can later appear as a semantic graph, a research trail, a feed card, a briefing or a decision view.

That is the product principle I would keep at the center of Conscient:

**Do not make the user rebuild context every time the interface changes. Maintain the state once, then project it into the form that is useful right now.**
