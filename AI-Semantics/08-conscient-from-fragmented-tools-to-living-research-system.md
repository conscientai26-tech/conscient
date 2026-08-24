# Conscient: from fragmented information tools to a living research system

I started thinking about Conscient because something felt increasingly strange about using AI for serious research.

AI has made it incredibly easy to acquire information. I can ask ChatGPT or Claude a complicated question and go several levels deeper in minutes. I can use Perplexity to find sources. I can follow people on X who constantly surface new ideas, papers and developments. I can save papers in Zotero, write notes in Obsidian, keep documents in Drive, and use a dozen other tools for different parts of the process.

Individually, many of these tools are very good.

The problem appears when the work continues for more than a single session.

A ChatGPT conversation can become extremely deep, but eventually it gets long enough that the conversation itself becomes part of the problem. Important assumptions are buried hundreds of messages earlier. Sources disappear into the transcript. A conclusion may survive, while the reasoning that produced it becomes difficult to recover.

Starting a new chat solves the clutter problem, but destroys continuity.

X has almost the opposite problem. It is excellent at constantly exposing you to new things, but it is not built for deep interaction with a body of research. You see a useful paper, a statistic, a thread or an announcement, and then the feed moves on.

Obsidian can preserve information very well, but the user has to do most of the work. You have to decide what to save, how to structure it, what it connects to, when something became outdated, and whether a new development changes an old note.

Zotero is excellent for sources, but it is not maintaining your evolving model of a subject.

Search finds information.

Chat reasons about information.

Feeds deliver information.

Notes preserve information.

Project tools turn some information into action.

But the full process is still fragmented.

That is the problem I am interested in.

Not "there are too many apps."

That would be a weak product thesis.

The deeper problem becomes visible if you ask what an ideal information process would actually have to do.

It would have to observe reality, acquire useful information, filter weak sources and repetition, preserve provenance, understand what the information means, connect it to what is already known, remember uncertainty and unresolved questions, detect when something changes, decide whether that change matters, bring it to the right person at the right moment, allow deeper reasoning, translate conclusions into action, observe the result, and then update the model again.

Roughly:

Reality → information acquisition → filtering → provenance → deduplication → structure → persistent state → reasoning → prioritization → delivery → action → feedback → updated state

Once I looked at the problem that way, the fragmentation became much more obvious.

We already have strong products for many individual pieces of this loop.

What we do not really have is one system that maintains the continuity between them.

The user is still the integration layer.

Conscient is my attempt to move more of that integration into the software itself.

## A research team for one person

The easiest way I have found to explain the idea is that Conscient should eventually feel less like another AI app and more like having a small research team around you.

A good research team does more than answer questions.

Someone finds information.

Someone checks sources.

Someone notices that five articles are all reporting the same underlying event.

Someone compares contradictory evidence.

Someone keeps track of what is still uncertain.

Someone remembers why a conclusion was reached three months ago.

Someone notices when new evidence invalidates an old assumption.

Someone watches the outside world for changes.

Someone turns all of that into something a decision-maker can actually use.

Most importantly, the researchers are not supposed to operate as completely isolated people who forget everything the others discovered.

They work from some form of shared state.

Shared questions.

Shared evidence.

Shared assumptions.

Shared disagreements.

Shared conclusions.

Shared memory of what has already been tried.

That shared state is what I care about most.

The interesting future is not one giant AI model doing everything.

Different models and systems can remain specialized.

One can search.

One can monitor.

One can compare sources.

One can reason deeply.

One can write.

One can generate a presentation.

One can eventually act.

The continuity should live underneath them.

## What happens if you give Conscient an entire framework?

This is probably the clearest example of what I want the product to become.

Imagine I spend several weeks developing a framework about AI infrastructure.

The framework contains ideas about energy, chips, datacenters, regulation, geopolitics, capital, industrial capacity, supply chains and technological diffusion.

Today that framework might be scattered across twenty ChatGPT conversations, five Claude chats, a folder of PDFs, browser history, screenshots, notes, spreadsheets, saved X posts and whatever happens to remain in my head.

I might understand it right now.

The system does not.

At best, individual applications understand small pieces of it.

With Conscient, I want to be able to put the framework into the system and have it become a persistent research object.

From that point onward, the system does not just store it.

It works around it.

Over the next week, month, year or several years, Conscient could continuously look for things that matter to that framework.

A new academic study.

A survey.

Government statistics.

A company filing.

A new regulation.

A primary-source announcement.

A research paper.

A geopolitical development.

A new technical bottleneck.

A counterexample.

A forecast that failed.

A new piece of evidence from an industry.

The important part is that Conscient should not simply send me everything containing the words "AI infrastructure."

That would just be another feed.

It should ask a much harder question:

What does this new information change inside the framework I already have?

Maybe a new paper strongly supports one claim.

Maybe a government dataset weakens an assumption.

Maybe a short announcement answers a question that has been unresolved for three months.

Maybe a development that looks unrelated on the surface has the same causal structure as something I have been studying elsewhere.

Maybe nothing important changed.

That last case matters too.

A good research system should be able to tell me that twenty new articles appeared but none of them meaningfully changed the state.

That is much more useful than producing twenty summaries.

## The feed should not optimize for attention

This leads to a very different idea of what a feed should be.

Most feeds ask something close to:

What is this person likely to click on?

What will keep them watching?

What are they currently interested in?

Conscient should ask:

What is the most useful next piece of information for this person's current model of the world?

That is a different objective function.

A long, excellent article can be nearly worthless to me if it repeats something I already understand.

A two-sentence statement from a primary source can be extremely valuable if it contradicts an assumption behind a decision I made six months ago.

So the system should care about things like source quality, novelty, redundancy, evidence value, uncertainty reduction, relevance to open questions, connection to active projects, personal relevance, state change and cognitive cost.

The idea is somewhat similar to data curation for AI models.

When training a model, you do not necessarily want to treat every available token as equally valuable.

Data can be filtered.

Deduplicated.

Weighted.

Mixed differently.

The goal is not maximum raw data consumption.

The goal is to improve the resulting model.

I think a similar principle can be applied to human information flow.

Conscient should not optimize for how much information a person consumes.

It should optimize for how useful each additional piece of information is to the person's current understanding.

That requires the system to know two things at once.

It needs some model of the world or topic.

And it needs some model of the user.

Not just:

Alex is interested in AI.

Something more like:

Alex is interested in how energy constraints, regulation, capital, war, industrial capacity and alliances affect technological development.

And eventually even more specifically:

Alex already knows claims A and B.

He remains uncertain about claim C.

He asked question D two weeks ago.

He follows event E.

This new source answers D and weakens C.

Now the information has a very different value.

## Events instead of piles of articles

This is why Event Objects are important to Conscient.

If ten publications report the same event, I do not necessarily want ten cards.

Those are ten observations of one underlying thing that happened.

The system should maintain the event.

What happened?

What changed?

Which sources reported it?

Which source was first?

Which source is closest to the event?

Which claims are confirmed?

Which claims contradict each other?

What is still uncertain?

What changed since yesterday?

Why does it matter to this user?

What should we watch next?

The event becomes a living object rather than a disposable piece of content.

The feed then becomes much more delta-oriented.

A normal system tells me:

Here is the story again.

A persistent system can tell me:

You already know most of this. This is the part that changed.

That difference becomes more important as AI generates more and more summaries, explanations and content.

If information becomes abundant, filtering for meaningful change becomes more valuable.

## Deep interaction should not disappear into a chat

The feed is only half of the product.

The user also needs somewhere to think.

I might open an event and ask the AI a difficult question.

Then a follow-up.

Then challenge the answer.

Then bring in another source.

Then write my own note.

Then develop a hypothesis.

Then decide that the hypothesis is probably wrong.

Then discover a connection to another topic.

In a normal chatbot, this becomes a transcript.

The transcript is useful while I am inside it.

Later it becomes difficult to navigate.

Conscient should try to preserve the useful structure of the reasoning instead.

Not every sentence.

Not every token.

The things that should survive.

What did I conclude?

Why?

Which source mattered?

What remained uncertain?

Which question opened another branch?

Which assumption was rejected?

What connection did I discover?

What would falsify the current interpretation?

Those things should update the same underlying state that powers the feed.

Then the loop becomes something like:

New event → useful question → deep conversation → framework update → graph update → better understanding of the user → better future information selection

The user is not just consuming information.

They are teaching the system what their actual research state looks like.

## The graph is not just a visualization

This is also why I think people can misunderstand the graph idea.

The goal is not to make a beautiful network of circles and lines.

The graph matters because useful knowledge is relational.

A source supports a claim.

A claim depends on an assumption.

A decision depends on a claim.

A new event weakens the assumption.

That means the decision might need to be revisited.

That relationship cannot be represented very well by a pile of independent documents.

The state therefore needs objects such as events, entities, claims, evidence, sources, hypotheses, questions, decisions, goals, tasks, outcomes and uncertainty.

Then relationships connect them.

Supports.

Contradicts.

Causes.

Depends on.

Updates.

Answers.

Weakens.

Strengthens.

Affects.

Produced by.

Tested by.

The graph is simply one way of making that structure visible.

And there should not be one graph.

There are at least several useful views.

One is the semantic graph.

It answers:

What does the system currently understand and how does it fit together?

Another is the research trail.

That one answers:

How did we get here?

A long conversation could become a simple line of expandable summaries.

Initial question.

First answer.

New connection.

Counterargument.

Revised conclusion.

New evidence.

Updated conclusion.

At first, each point could be one sentence.

Tap it and you get a fuller explanation.

Tap deeper and you see arguments, data and sources.

At the deepest level, you can recover the original conversation.

You keep the path without forcing the person to reread hundreds of messages.

There could also be a timeline of how the actual state changed.

January: hypothesis A looked strong.

March: one assumption weakened.

April: the hypothesis was revised.

August: new evidence contradicted what remained.

That would make it possible to inspect your own thinking over time.

Not just what you believe now.

How you got there.

## The information compiler

There is a larger architectural idea underneath this.

Most information today is stored in the form in which it happened to be consumed.

A meeting becomes a transcript.

A research process becomes a report.

A discussion becomes a chat.

A lesson becomes a video.

A project becomes a collection of documents.

A thought becomes a note.

But AI is making it much cheaper to translate information between forms.

If that continues, it becomes less obvious that the final format should be the place where knowledge permanently lives.

Maybe the more useful architecture is to store a deeper intermediate state.

For example, the inputs could be:

text

documents

conversations

meetings

videos

messages

databases

external events

sensor data

personal decisions

Then the system extracts a more structured representation:

entities

events

claims

evidence

sources

causes

time

uncertainty

contradictions

goals

decisions

dependencies

relevance

open questions

outcomes

Once that state exists, it can be rendered into many different forms.

A report.

A presentation.

A podcast.

A briefing.

A feed.

A lesson.

A dialogue.

A decision memo.

A video script.

A project plan.

An agent task.

This is why I sometimes think of the architecture as an information compiler.

The presentation becomes an output rather than the source of truth.

A research team could maintain one research state and create a paper, presentation, lecture and grant application from it.

A company could maintain one project state and generate a board presentation, technical plan and executive briefing from the same underlying information.

A person could listen to part of the state through voice while walking, then open the same material as a graph later, then ask questions about it in chat.

The representation changes.

The state remains.

That is what I mean by:

State first, interface second.

## A personal cognitive system

If this works for research, the same architecture can gradually become more personal.

The system could eventually maintain more than interests.

It could contain parts of a person's ongoing intellectual state.

What goals are active?

Which projects compete for time?

Which hypotheses have been open for months?

Which assumptions support important decisions?

Which arguments changed the person's view?

Which predictions did they make?

Which of those predictions were wrong?

Which parts of their understanding are stale?

Which concepts do they probably understand?

Which prerequisite are they missing?

Which contradiction has never been resolved?

Then AI can become much more useful than a chatbot that remembers a few facts.

Imagine the system notices:

A new development contradicts an assumption that sits behind three of your current decisions.

Or:

You are making the same argument you rejected eight months ago, but under different terminology.

Or:

This prediction failed. The interesting part is not that the outcome was wrong, but that the assumption behind it repeatedly fails in similar cases.

That begins to look more like an external cognitive system.

Not a replacement for thinking.

A structure that allows thinking to compound over longer periods than biological memory can reliably manage.

## A system that can test your thinking over years

This is particularly interesting for research, investing, strategy and forecasting.

Today it is easy to rewrite your own history.

You make a prediction.

Six months later, something different happens.

You vaguely remember that you were "basically right."

A persistent system could keep the actual structure.

Prediction.

Reasoning.

Assumptions.

Expected consequences.

What would falsify it.

Then reality happens.

The system can compare the two.

What was right?

What was wrong?

Was the outcome bad because the reasoning was bad?

Or was the reasoning good and the outcome simply low probability?

Which assumption caused the error?

Has the same assumption failed before?

That turns the graph into something more than memory.

It becomes a long-term feedback system for improving judgment.

## From information state to executable state

There is another step after that.

Suppose the graph contains:

Claim A depends on Assumption B.

Decision C was made because A looked true.

Project D depends on Decision C.

Then new evidence weakens B.

A passive graph stores this fact.

An active graph can do more.

It can flag A.

It can tell the user that C may need to be reconsidered.

It can show that D is downstream.

It can generate a new research question.

It can ask an agent to investigate whether B really failed.

It can prepare a decision memo.

Now the graph is not only describing knowledge.

It is influencing what should be checked, explained, decided or done next.

That is what I mean by executable state.

## Work Conscient

The same structure applies to teams.

I do not think the right approach is to rebuild Slack, Notion, Asana, Zoom and Microsoft Office inside Conscient.

Those products already exist.

The deeper problem in work is the same fragmentation problem.

Information enters through meetings, messages, documents, customer conversations, dashboards and external events.

Somewhere a decision is made.

Somewhere else someone creates a task.

The task changes a project.

A new external event makes the original assumption outdated.

The next employee can see the decision but no longer knows why it was made.

A project can therefore look organized while the reasoning underneath it slowly disappears.

A Work version of Conscient should maintain the current state of the work.

What are we trying to accomplish?

What changed?

What is blocked?

Which decisions are unresolved?

Why was this decision made?

What evidence supported it?

Which project depends on it?

What happened since my last visit?

What external development matters to my role?

What do I need to know before the meeting?

What should happen next?

A project room would not just be another folder.

It could contain a Project Pulse showing the current state.

A graph of dependencies.

Files connected to the decisions they affected.

Meetings connected to the tasks and decisions they produced.

A timeline.

Risks.

Open questions.

Upcoming milestones.

And every person would see a slightly different projection depending on their role.

A developer cares about technical blockers.

A researcher cares about evidence and unanswered questions.

A CEO cares about decisions, risk, resource allocation and major external changes.

The underlying project state can remain shared.

The view changes.

## Meetings should become state changes

Meetings are a good example of the architecture.

A meeting is not valuable because it produced a transcript.

The important question is:

What changed because this conversation happened?

Was a decision made?

Was an assumption rejected?

Was a task created?

Did responsibility move to another person?

Did a conflict remain unresolved?

Did a project timeline change?

Did someone mention evidence that should update the graph?

The transcript is useful as provenance.

It is not the primary output.

After a meeting, Conscient could produce a reviewable state update.

These decisions were made.

These tasks were created.

These questions remain open.

These claims changed.

These documents were referenced.

These projects are affected.

The participants confirm or correct it.

Then the organizational state updates.

Now a meeting becomes part of the company's memory instead of another recording nobody watches again.

## The connection to the outside world

This may be one of the most important differences between Conscient and normal enterprise knowledge software.

A company does not exist only inside its own documents.

Projects are affected by the outside world.

Competitors.

Regulation.

New research.

Markets.

Technology.

Customers.

Politics.

Supply chains.

The same external information system that powers Personal Conscient could become useful for work.

Imagine someone is working on battery technology.

Their work state tells Conscient what projects they are responsible for, which assumptions are important and what questions remain unresolved.

The external information layer watches new papers, regulations, competitors and industry changes.

Then Conscient can recognize:

This new regulation affects Project X.

This paper weakens a technical assumption behind Project Y.

This competitor announcement matters to the strategy team.

This market change is irrelevant to most employees but highly relevant to this specific person.

That creates a bridge between organizational state and the changing external world.

## Microsoft does not have to be the enemy

This also changes how I think about existing work platforms.

Conscient does not necessarily need to replace Microsoft.

Microsoft can remain where a lot of work is actually communicated and produced.

Teams for communication.

Outlook for email.

Calendar for meetings.

OneDrive and SharePoint for files.

Word and PowerPoint for output.

Conscient can sit around that environment and maintain the state behind the work.

It can understand what the person is working on, within the permissions they have granted.

It can monitor relevant external information.

It can identify something that matters.

Then the user can say:

Send this to the team.

Conscient creates the relevant summary or briefing.

Microsoft carries it.

The distinction is roughly:

Microsoft is where work happens.

Conscient maintains the model of what matters, what changed and what should update the work.

That seems much more realistic to me than trying to recreate the entire workplace software stack.

## AI agents have the same fragmentation problem

The same problem becomes even more obvious with agents.

Imagine a research agent, coding agent, planning agent, monitoring agent and communication agent.

Today they often behave like five employees with terrible internal communication.

Each has a prompt.

Its own context.

Its own logs.

Its own temporary memory.

The research agent learns something important.

The coding agent does not necessarily know.

The coding agent changes an implementation.

The planning agent may still operate on the previous project state.

A shared graph could become their working environment.

The research agent adds evidence.

The coding agent sees not only the task but why the feature exists.

The test agent records an outcome.

That outcome changes confidence in an assumption.

The planning agent recognizes that the timeline needs updating.

The monitoring agent sees an external change that affects the project.

The human does not need to manually copy context between all of them.

This is where Conscient can move from a personal research product into agent coordination infrastructure.

The model is not the core.

The shared, typed, persistent state becomes the core.

## Portable state between AI systems

There is another implication I find important.

Today, changing AI systems often means losing accumulated context.

One model knows your research history.

Another knows your code.

Another knows your documents.

Another knows your calendar.

The user effectively exists as several partial models inside different companies.

A user-controlled information state could separate accumulated context from the model provider.

Then perhaps Gemini researches.

Claude writes.

Codex implements.

Another model explains through voice.

But they can all receive the relevant parts of the same underlying state.

The model changes.

The accumulated understanding does not disappear.

That could eventually become an infrastructure product in its own right.

## Education

The same architecture also changes how I think about AI education.

A textbook is mostly linear.

But knowledge is not.

Concept C may require A and B.

The student may already understand A but not B.

A normal course still walks through the same order.

A structured knowledge state can model prerequisites directly.

Then the system can choose a different path for every student.

Not just a different tone.

A different route through knowledge.

The same underlying graph can become a short explanation, deep conversation, quiz, historical derivation, visual map, podcast or practical exercise.

The curriculum does not have to be fully written in advance.

It can be generated from the relationship between the knowledge state and the student's state.

## Science

Science is already graph-shaped in substance even though it is mostly published as linear papers.

Hypotheses depend on assumptions.

Experiments test claims.

Datasets support conclusions.

Replications disagree.

Methods are reused.

Fields sometimes discover structurally similar ideas using completely different terminology.

A scientific state could make those relationships explicit.

Then AI could ask much more interesting questions.

Which important claim rests on weak evidence?

Which assumption is repeatedly inherited but rarely tested?

Which two fields seem to describe the same structure?

Which result contradicts a widely accepted conclusion?

Which open question becomes interesting when two previously separate findings are connected?

The output could still be a paper.

But the paper would be one projection of the deeper research state.

## Investing and strategy

Investing is another obvious example.

An investment thesis should not just be a document you wrote once.

It contains claims.

Assumptions.

Expected outcomes.

Risks.

Counterarguments.

Companies.

People.

Technologies.

Markets.

Events.

Numbers.

The system can monitor reality against that thesis.

Two developments strengthen it.

One new development weakens a critical assumption.

A forecast missed.

A valuation changed.

The important question becomes:

What changed in the thesis?

The same applies to strategy.

A company decides to enter a market because three assumptions appear true.

Six months later one assumption fails.

Most organizations are bad at connecting the new fact back to the original decision.

A persistent decision state makes that connection possible.

## Media

Media could work similarly.

A newsroom currently produces articles, newsletters, podcasts, scripts and social posts as separate artifacts.

A large amount of the underlying information is duplicated across those formats.

A newsroom could instead maintain an event state.

The state contains facts, sources, uncertainty, timeline, actors, claims and updates.

Then the newsroom produces different outputs from it.

Breaking update.

Article.

Podcast.

Newsletter.

Video script.

Timeline.

Source overview.

If a central fact changes, the underlying state changes first.

Every format can then be updated from the same source of truth.

## What Conscient should not become

The danger with a broad architecture like this is obvious.

It can become a list of everything software might someday do.

That would be useless.

Conscient does not need to build every possible application.

The point is to identify the common layer underneath them.

Persistent state.

Provenance.

Events.

Claims.

Evidence.

Questions.

Decisions.

Goals.

Dependencies.

User state.

Time.

Permissions.

AI orchestration.

Interfaces can remain separate.

Some may belong inside Conscient.

Some may be integrations.

Some may become separate products.

Some may never be worth building.

The important thing is that they can operate on the same basic informational architecture.

## What is still missing

The vision is much clearer than the implementation.

Several hard problems still have to be solved.

The information grammar needs to become more precise.

What exactly counts as an Event?

When is something a Claim rather than an Observation?

How do we represent competing hypotheses?

How should uncertainty propagate through relationships?

How do we represent time properly?

How do we know whether new evidence merely adds information or actually changes state?

When should the AI update the graph automatically?

When should it ask the user?

How do we prevent the graph from becoming an enormous junk drawer?

What gets compressed?

What gets forgotten?

What remains accessible only through provenance?

How do we model what the user knows without pretending certainty?

How do we measure whether one feed item actually had more information value than another?

How do we distinguish an interesting update from one that genuinely improves future decisions?

How do permissions work when Personal and Work state coexist?

How do agents update shared state without corrupting it?

How do we make every important AI modification reversible?

How does a user export their state and take it to another system?

How much of the pipeline can run cheaply without sending everything through an expensive frontier model?

Those are not secondary implementation details.

They are part of the research problem.

And there is one especially important question:

How do we know the whole idea is useful before building the enormous version?

## The first thing that actually has to work

Conscient does not need to prove that it can become an operating system for human knowledge, companies and AI agents.

That would be absurd as a first milestone.

The initial question is much smaller.

Can a persistent Event Workspace become useful enough that someone returns to it when the underlying topic changes?

Can Conscient remember enough of what matters that the user does not have to reconstruct the research?

Can it identify genuinely useful updates instead of simply producing more content?

Can the user go from an event into deeper research, return later, and feel that the system preserved the thread?

Can it save time?

Can it improve orientation?

Can it surface something the user would otherwise have missed?

If that does not work, the larger architecture does not matter.

If it does work, many of the larger ideas start to become natural extensions rather than speculative features.

A personal research state can become a shared research state.

A shared state can become a company state.

A company state can become a working environment for agents.

A working state can become infrastructure used by other applications.

That is the path I currently see.

## The simplest way I can explain the whole idea

Conscient begins as an attempt to give one person something closer to a persistent research team.

You can give it the framework you are working on.

Instead of leaving that framework trapped inside chats, notes, documents and your own memory, Conscient tries to turn the useful parts into a living state.

Then it keeps working around that state.

It finds new information.

It filters repetition.

It watches sources.

It notices changes.

It remembers unresolved questions.

It lets you think deeply with AI.

It preserves the useful structure of those conversations.

It connects new evidence to old claims.

It tells you when something actually changed.

It can eventually turn the same state into a graph, briefing, presentation, podcast, decision memo or another interface.

The long-term bet is that information should not remain trapped in the form in which we happened to encounter it.

A chat is a useful interface.

A feed is a useful interface.

A note is a useful interface.

A presentation is a useful interface.

A voice conversation is a useful interface.

None of them need to be the permanent home of the underlying knowledge.

The state can exist underneath them.

And if that state becomes rich enough, it can become more than memory.

It can become the place where people, AI systems and eventually teams keep track of what is known, what is uncertain, what changed, why decisions were made and what should happen next.

That is the larger idea behind Conscient.

Not another place to store information.

A system for keeping an evolving model synchronized with reality.
