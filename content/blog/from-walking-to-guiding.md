---
title: "From Walking to Guiding"
description: "I use the history of maps, from walking a trail to asking a local guide, to describe seven levels of AI systems, what each level adds, where it falls short, and how evaluation changes at each step."
created: 2026-12-17
modified: 2026-12-18
status: finished
confidence: likely
importance: 7
tags: [intelligence/ai, technology/innovation, thinking/mental-models]
---

When a team says it’s “using AI,” that can mean almost anything. It might be one person who is good at prompting a chatbot. It might be a system that pulls live data, runs inside daily work, and improves as people correct it. Both are real, but they are far apart, and I’ve struggled to describe the distance between them.

The analogy that has helped me most is maps. Over a long stretch of history, knowledge of how to get somewhere moved from one person’s memory into systems that update themselves while you drive. When I look at that history, I see seven fairly distinct levels. Each one adds something the level below it lacks, and each one runs into a limit that the next level exists to fix. I think AI systems are climbing the same ladder, much faster, and that knowing where a system sits on it says a lot about what to build next.

We argued in an earlier post that [[you-are-not-using-ai-enough|most people still use AI near the bottom of what it can do]]. This essay is my attempt to describe the rest of the climb and to think through what changes at each step.

![A route drawn over contour lines, climbing through seven numbered points from a dotted path at point 1 to a target at point 7, with a dashed arc curving from point 7 back toward point 2](images/from-walking-to-guiding-1.png)

*From walking to guiding*

## Information and knowledge

Before getting to the levels, I want to be precise about two words, because the whole framework turns on them. I’m using the definitions from [[why-we-have-the-data|Why 'We Have the Data' Is Never the Same as 'We Know What to Do']]. Information is data placed in context, and it describes a situation. Knowledge is information applied to a specific task. It gets made when someone uses information to decide what to do, and it’s judged by whether it helped them act.

A map is information. Knowing which route to take tonight, given where you’re going and why, is knowledge. Nobody can hand you that in advance, because it depends on your purpose and your situation at the moment you act.

Once I started separating the two, the ladder made more sense to me. At the bottom, a person has knowledge, made by doing, but it can’t move. The middle levels are about making information move, by making it transferable, lasting, and trustworthy, while the person still does the work of turning it into knowledge. The upper levels shift more of that knowledge-making into the system, until at the top the system makes knowledge together with the person. The top ends up looking a lot like the bottom, which I’ll come back to.

![Staircase diagram titled "The seven levels" with steps labeled 1. Walk (experience), 2. Tell (transfer), 3. Draw (persistence), 4. Standardize (trust), 5. Digitize (computation), 6. Sense (awareness), and 7. Guide (judgment), grouped as tacit knowledge, information moves out, and knowledge-making moves in, with a dashed arc from Guide back to Tell labeled "returns to conversation, backed by the full stack"](images/from-walking-to-guiding-2.png)

*The seven levels*

## The seven levels

Here is the whole ladder in one place. The rest of the essay works through it a level at a time.

| Level | Example | What it adds | Where it falls short | How it's evaluated |
| --- | --- | --- | --- | --- |
| 1. Walk | A local who knows the trails by heart | **Experience.** Knowledge made by doing the work firsthand and tied directly to action. | The knowledge lives and dies with one person | The expert's own judgment, which nobody else can see |
| 2. Tell | Spoken directions, trail blazes, cairns | **Transfer.** Information passes from one person to another. The listener still has to turn it into knowledge by acting on it. | The information needs the teller present, and degrades as it's retold | Anecdotes that travel with the advice |
| 3. Draw | A hand-drawn map, a printed tourist map | **Persistence.** Information lives in an artifact that outlasts its author and can be copied and shared. | Each artifact follows its author's own rules, and copies spread errors | The author spot-checks their own artifact |
| 4. Standardize | USGS topographic maps, a Rand McNally road atlas | **Trust.** Shared conventions make information readable and combinable by anyone, and measurement checks it against reality. | The information is static, and the reader still has to make all the knowledge | A shared test set checks information for accuracy |
| 5. Digitize | MapQuest printouts, early Google Maps | **Computation.** The system starts making knowledge, turning information into an answer for a specific request. | The knowledge it makes ignores where you are and what's happening now | Automated tests run on every change and judge answers to each kind of request |
| 6. Sense | Waze, the blue dot in Google Maps | **Awareness.** The knowledge the system makes fits the user's context and current conditions, and it improves as people use it. | The knowledge fits the request without knowing its purpose | Live monitoring, with user corrections feeding new test cases |
| 7. Guide | A local guide who knows the roads and your plans | **Judgment.** The system makes knowledge together with the person, tied to their purpose, while leaving the choice with them. | It frames your choices by deciding which options to show, and leaning on it can weaken your own judgment | Human review of whether the person was helped to decide well |

## Climbing the ladder

### 1. Walk

Before anything is said or written, knowledge of a place lives in the people who move through it. Someone who has walked a valley for years knows where the water is and which shortcuts aren’t worth taking. That is knowledge in the full sense, made by acting and tied to what the person is trying to do.

The AI version is one person who has learned to work well with a model. They know which requests it handles, where it goes wrong, and how to phrase things. Most of that is tacit. They’re also the only eval. They catch mistakes because they know the work, and nobody else can see that judgment or reuse it.

The limit becomes obvious the moment someone else needs what that person knows. They turn into a bottleneck, and when they leave, the knowledge leaves with them. The way out is to start explaining it.

### 2. Tell

Directions let someone follow a route they’ve never seen. Trail markers do the same thing for whoever comes along later. What moves in both cases is information. The person giving directions strips out what only mattered to them and keeps what someone else could use, and the listener has to rebuild knowledge from it by acting.

In AI, this is a team trading what works in meetings and Slack threads. I think this step is harder than it looks, because experts often can’t tell which parts of what they know actually matter. Evaluation goes through the same translation. An expert’s private sense that the model is wrong becomes a spoken rule of thumb, something like “double-check the dates, it gets those wrong.”

Told information needs the teller present, and it loses detail every time it’s passed on. A tip that worked on last year’s model can quietly stop working on this year’s, and nobody notices, because nothing recorded why it worked. The fix is to write it down.

### 3. Draw

A drawn map outlasts its maker and travels without them. In AI, this is the saved prompt template, the custom assistant, the shared library. Writing something down forces choices about what to include, and the checks often get written down too, as a few example inputs saved next to the prompt. I think of those examples as the seed of an eval set, though at this stage nobody treats them that way.

The trouble is that every artifact follows its author’s rules and was built for its author’s situation. One team’s prompt assumes inputs another team doesn’t have. Copies also spread errors as faithfully as they spread good practice. European mapmakers drew California as an island for generations because they copied each other instead of checking. A prompt library can grow large while nobody knows which entries still work, and that is what pushes toward standards.

### 4. Standardize

Standardization gave maps a common grid, a consistent legend, and careful measurement of the ground. It adds trust, and I’ve come to think it does this in two separate ways. Shared conventions make information readable and combinable by anyone. Measurement makes it correct. The two are independent, and a map can follow every convention and still be wrong.

For AI, the conventions are shared schemas, structured outputs, standard interfaces like the Model Context Protocol, and an agreed definition of what a finished task looks like. The measurement is evaluation. This is the level where evals stop being personal. A team writes down what correct means, collects cases that test it, and runs them the same way every time. At this stage the evals mostly check information for accuracy.

Socially, I think this is the hardest transition. Teams have to give up their own formats and agree on what good looks like, and none of it is visible to the people who use the system. That’s probably why it gets skipped so often. Its limit is that the result is static. Trustworthy information still sits there waiting for a person to read it and make the knowledge themselves.

### 5. Digitize

Once maps became data, you could type in two addresses and get a route. The system started making knowledge for a specific request, which is a real change in who does the work.

In AI, the workflow gets built into software. A prompt template that people run by hand becomes a step in a production pipeline, like one that reads incoming support tickets and routes them. This only works on top of standardization, because software can only compute on information with a consistent structure and a known meaning. Evals move into the pipeline too. They become automated tests that run on every change, and they start judging how well the system’s answers serve each kind of request, along with whether its facts are right.

The limit is that the knowledge it makes is generic. A MapQuest printout didn’t know where you were, and one missed turn made it useless. An AI system at this level answers well in general and poorly for this user, this account, or this week.

### 6. Sense

The blue dot told the map where you were. Waze went further. Every driver’s phone reported position and speed, so the map knew about a jam as it formed, and using it also updated it.

In AI, this is a coding assistant that reads your whole repository, or an assistant connected to your email and calendar. The system now has two new inputs, your context and current conditions, plus a loop that feeds what happens back into it. Deciding what the model should see and keeping it current is what I’ve called [[the-curation-problem|the curation problem]], and I think it becomes the central engineering question here. The eval set can no longer stay fixed. Production monitoring, user corrections, and new failures keep feeding it, and part of what needs evaluating is the curation itself, meaning whether the system saw the right context.

The limit is subtler. The system optimizes the request as stated. When Waze sent commuters down quiet residential streets, it was working exactly as designed, and some towns responded by closing streets to through traffic. Knowing your situation doesn’t tell the system what you’re actually trying to do.

### 7. Guide

The top level is easiest for me to picture as a person, a local who knows the roads and also knows your plans. They’ll tell you the highway is fastest, and that the coast road is worth ten extra minutes if you’re not in a hurry. They don’t take the map away from you. You look at it together.

An AI guide asks what you’re optimizing for, lays out the options and what each one costs, and explains its reasoning before recommending anything. It makes knowledge with you, tied to your purpose, and leaves the choice with you. [As AI makes outputs cheap, judgment becomes more valuable](https://medium.com/99p-labs/an-afternoon-talking-ai-at-cu-boulder-1a64a83db717), and a guide is built around that. Evaluation gets harder here, because there’s often no single right answer. The questions become whether the system drew out your purpose, surfaced the trade-offs that mattered, and left you better able to decide. Those usually need human review, which brings evaluation back to someone who knows the work.

Curation changes shape here too. At every level below, someone outside the model decides what it should see, and the model rarely says what it’s missing. A guide has to do exactly that, to notice a gap and ask for it, the way a good local asks where you’re staying before recommending a route. In the curation post I called this gap-reporting and argued it’s the most important open question in the area. Older fields like librarianship kept a person at the point of need who could ask clarifying questions. Many AI systems removed that person, because the model reads information directly and can’t yet ask good questions. A guide is an attempt to put that conversation back.

The guide has limits of its own, and I think they’re the most interesting part of the framework. It depends on the person being able to say what they want, and people often can’t until they see the options. It shapes the decision by choosing which options to show, so its framing quietly becomes part of your purpose. And a person who leans on a guide long enough may stop forming judgment of their own, the same way people who rely on GPS get worse at finding their way. I don’t know yet what comes after this level, or whether the answer is a level at all.

## What I see across the levels

A few patterns keep showing up when I step back and look at the whole ladder.

### Information moves out, and knowledge-making moves in

![Diagram titled "Information moves out, knowledge-making moves in" in which the information line stays as one line at Walk and Tell, splits into three at Draw and Standardize, and fans into a network from Digitize to Guide, while the knowledge-making line is done by the human only through Standardize, splits into a human line and a system line at Digitize and Sense, and joins as "together" at Guide](images/from-walking-to-guiding-4.png)

*Information moves out, knowledge-making moves in*

From Tell onward, information moves one step further from any individual at each level. It goes from speech to an artifact, to a convention, to software, and finally to a system many people update at once. Each step makes it available to more people. Knowledge doesn’t travel that way, because it only exists at the moment someone applies information to a decision. What the levels really change is who does that making. At the bottom, the person does all of it. At the top, the system does it with them.

Each step also costs something. A hand-drawn map shows the landmarks that mattered to its maker, and a road atlas shows the landmarks that matter to everyone. What usually gets lost is the specific, situational detail that made an expert good at the work. When I think about moving a workflow up a level, I try to name which parts of that detail need protecting before they disappear.

### Evaluation evolves with the system

![Table titled "How evaluation and curation evolve" listing, for each of the seven levels, evaluation as private judgment, rules of thumb, saved examples, shared test set, automated pipeline, live monitoring, and human review, and curation as expert's mind, speaker's edit, author's template, shared schema, retrieval pipeline, live context loop, and gap-reporting dialogue, with an arrow from checking information for accuracy to checking knowledge for fitness](images/from-walking-to-guiding-5.png)

*How evaluation and curation evolve*

Every level has some way of checking whether the work is good, and the method changes as the system climbs. It starts as one expert’s private judgment, becomes rules of thumb passed along with advice, and then becomes a few example inputs saved next to a prompt. At Standardize it turns into a shared test set. After that it becomes automated tests in a pipeline, then continuous monitoring fed by real use, and finally human review of whether someone was helped to decide well.

What gets measured shifts along the way. Lower levels check information for accuracy, and higher levels check knowledge for fitness, meaning whether it helped someone act. I also think it’s easy to confuse consistency with correctness here. Structured outputs feel trustworthy because they look clean, but a system can be consistently wrong, and a tidy format can make wrong answers more convincing. A team that keeps running only accuracy checks on a system at Sense or Guide is checking the map when the real question is whether the trip went well.

Evals are also how you know whether climbing helped at all. Without them, a team can’t tell whether moving up a level made things better or quietly made them worse. Curation deserves its own evals as well. Holding the model constant and changing only what it sees is often the fastest way to learn whether a failure came from the model or from the information it was given.

### Curation runs through every level

If knowledge is information curated toward a task, then curation is the act that turns one into the other, and the ladder is also a story about who does the curating. At Walk, the expert curates in their head without noticing. At Tell and Draw, whoever passes the information on decides what to keep and what to leave out. At Standardize, the team curates by agreeing on a schema, which settles what is worth representing at all. A map is useful because it leaves most of the world out, and these early choices decide what a system will ever be able to notice.

From Digitize up, the system starts curating for itself. A retrieval pipeline picks what the model sees for each request, and it has to choose before the task runs, so every choice is a bet on what will turn out to matter. At Sense the bet has to be renewed constantly, because information goes stale, and stale information delivered with confidence can be worse than none. More context isn’t automatically better either. Every piece of information added to a finite context displaces something else, and irrelevant material can dilute what matters.

I’ve called this cluster of questions [[the-curation-problem|the curation problem]], and one idea from that post keeps coming back to me here. Automating curation doesn’t make the problem go away. It moves it up a level, because the automated curator carries its own assumptions, and those drift too. Each rung of the ladder automates another curation decision and inherits that risk. When a system misses something important, I’d look first at who curated what it saw, and when that decision was last revisited.

### Users become part of the map

At the sensing level, users stop being only readers and become sources. Waze got better because people drove with it open. That loop is powerful, and it also learns from whatever users do, including their shortcuts. If people routinely accept a mediocre answer because fixing it takes too long, the system may learn that the mediocre answer was fine. I’d treat feedback with the same suspicion as any other data source.

## Prototypes and the ladder

People who build AI apps often talk about going from zero to one and then from one to n. Zero to one means getting something to work at all. One to n means getting it to work for many people. The ladder gives a more precise way to see both moves, and it explains why so many prototypes stall after an impressive demo.

![Table titled "Prototypes and the ladder" showing where zero to one and one to n fall on the seven levels, with stages zero (Walk), zero to one (Tell, Draw), one (Draw, though it looks higher), one to ten (Standardize), ten to n (Digitize, Sense), and n to better (Guide), and for each stage what it looks like and what moving on requires](images/from-walking-to-guiding-6.png)

### Zero to one proves the knowledge

A prototype proves that, for one kind of decision, a system can turn information into something useful. That is real and worth proving. Structurally, though, most prototypes sit low on the ladder. The builder is the Walk-level expert. They know which inputs work, how to phrase the request, and when the output is wrong. The prototype itself is a Draw-level artifact, a prompt plus hand-picked context and a few examples that look good. The builder curates what the model sees by hand, and the builder is the only eval.

### Why demos look higher than they are

A good demo can feel like level 6 or 7. The system seems to know the context and reason through a decision. What the audience doesn’t see is that the builder is acting as the local guide. They picked the trip, chose the inputs, and know which answers to trust. A demo is a hand-drawn map of one trip, shown while its author walks you through it. It can look like Waze while it’s built on a sketch.

When I see an impressive prototype, I try to ask which rungs it is actually standing on and which ones the builder is supplying by being in the room.

### One to n means building the rungs under the demo

Going from one to n means strangers using the system, on inputs the builder never saw, over months while the world changes, without the builder present. Each of those conditions needs a level the prototype skipped. New users need the builder’s sense of when the system is wrong put into words. New inputs need Standardize, with a shared definition of correct and an eval set built from the demo’s examples. Running without the builder needs Digitize, with the workflow and its checks built into software. Working over time needs Sense, with live context, fresh information, and feedback from use.

I don’t think one to n is a single move. It’s at least two. One to ten is getting a first team to use the system without you, and its hard part is Standardize. Ten to n is running it as a system inside everyday work, and its hard parts are Digitize and Sense. After that comes a third move, from n to better, where the question shifts from whether the system works for everyone to whether it helps each person decide well.

### What this means at the prototype stage

This framing changes what a prototype should try to prove. Before building, write down the decision the prototype supports and how you’d judge a good answer. If those sentences are hard to write, the demo won’t prove anything that scales. Save every example from the demo, especially the failures, because they are the seed of the eval set you’ll need at one to ten. And be honest about the distance between the demo and the product. It is usually the rungs between Draw and Sense, and Standardize is the one most likely to be skipped.

## What this means for building

![Table titled "Start from the limitation" pairing each limitation with a next step, where work stops when one person is out (write it down), prompts drift and nobody knows what works (add schemas and shared evals), outputs are consistent but work is manual (build into software), right in general but wrong for this user (add live context and feedback), and answers the prompt but misses the point (co-create with purpose)](images/from-walking-to-guiding-7.png)

*Start from the limitation*

If I had to compress all of this into advice for someone building with AI, it would come down to three things.

The first is to start from the limitation instead of the level. It’s tempting to ask what level a system is at, but the more useful question is what keeps going wrong. When work stops because one person is out, the system is at Walk or Tell, and the next step is getting that knowledge into words and then onto paper. When every team’s prompts look different and nobody knows which still work, it’s at Draw, and it needs standards and evals. When outputs are consistent but people still do the work by hand, it needs software. When answers are right in general and wrong for this user, it needs context and live data. When the system does what it was asked and misses the point, it needs purpose.

The second is not to skip standardization. Waze couldn’t have been built on hand-drawn sketches, and agents can’t be built on a pile of personal prompts. I suspect this is where many agent projects stall. Teams go from saved prompts straight to autonomous agents without agreeing on inputs, outputs, or how to tell whether anything worked, and then they have no way to know whether the agent is helping. Much of the AI use I see still sits at the second and third levels, even when the conversation is about the sixth and seventh.

The third is to know when to automate and when to guide. Plenty of work should simply be automated. If the task is well defined, the stakes are low, and a good answer looks the same for everyone, there’s no reason to ask anyone anything, the same way nobody needs a conversation about which exit to take on a familiar commute. A guide matters where purpose varies from person to person and a wrong turn is costly. In those cases, people have good reasons to keep looking at the map. They look to choose where to go, to compare options, to understand the territory well enough to cope when the system fails, and to check that the route makes sense. I’d build those systems to support all of that rather than hide it.

## Where I’m unsure

The history of maps wasn’t a clean progression, and I don’t expect AI to be one either. Levels overlap, and the old ones never disappear. People still give directions out loud. Any organization will have work at every level at once, and that’s fine, since not every task needs a guide.

I’m also not sure the order is fixed. Maps were digitized before they went live, but in AI, feedback loops sometimes show up early, with people correcting outputs before the work is built into software. That could be a real difference, or it could be a sign that a step got skipped. As with [[learning-through-uncertainty|any plan for open-ended technical work]], I’m treating this framework as a set of working hypotheses and expect to revise it.

## Closing thoughts

If each level adds one thing and runs into one limit, then no model upgrade or new tool will carry a team to the top of the ladder. I read that as a scoping instruction. The practical program is to find the limit a system is running into, build the level that fixes it, measure whether it helped, and only then climb again. The top of the ladder turns out to look like the second rung, a person telling you the way, except now with standards, measurement, computation, and live data behind the conversation. Teams have spent a few years building better maps and faster ways to read them. My bet is that the guiding is now the problem.

If you’re building with AI, here’s one exercise for this week. Pick a system and write down, in a few sentences, which level it sits at, the limit it keeps running into, and how you’d know if the next level fixed it. If you can’t say how you’d know, the system needs evals before it needs anything else.

*Originally published on the [99P Labs blog](https://medium.com/99p-labs/from-walking-to-guiding-82d46e053371) on 2026-12-17.*

## See also

- [[the-curation-problem|The Curation Problem]]
- [[why-we-have-the-data|Why 'We Have the Data' Is Never the Same as 'We Know What to Do']]
- [[you-are-not-using-ai-enough|You Are Not Using AI Enough]]
