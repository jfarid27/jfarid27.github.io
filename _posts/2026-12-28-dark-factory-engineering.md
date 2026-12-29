---
layout : post 
title  : Dark Factory Engineering
snip   : What does it mean to create an a software engineering system
---

# What Is Going On in Software Engineering

Much of the discussion around senior engineers and the current Software Development Lifecycle
obviously can be attributed to AI. Personally within my own circles, I believe the main complaint
is a disconnect about actions. Specifically, what's actually necessary.

I've been seeing more posts around the theory of "Dark Factory" Software engineering, which I
believe encapsulates the actions that are actually necessary.

# Bits and Atoms

Most people by now have read [Google's SDLC whitepaper](https://www.kaggle.com/whitepaper-the-new-SDLC-with-vibe-coding) which
does a great job of explaining the level of "atoms" of coding. I would first say using an appropriate agent and harness is the
bit level, where this is the lowest level of development. What the "vibecoding" era brought were interesting conversational
theories on how to develop software, especially just using your voice. While this is great, I believe the industry realized
it doesn't actually scale. Moving to multi-agent development and directing 7 agents via voice at the same time isn't
engineering and likely makes your neighbors believe you're insane.

Google's paper at least specified an approach to handle a single agent in a single loop:
- Generate a goal
- Write specifications and tests
- Allow the agent and yourself to direct development
- Test and validate.

What engineers quickly realized is this can be automated directly with goals, and models got good enough to write their own
tests. With the Agent/Harness as the lowest level, and setting goals as the level where we define atomic work, we need to
put the atoms together. This is where the Dark Factory comes in.

# What is a Dark Factory and Why Engineers Are So Angry

The earliest discussion I've seen of a [software dark factory came from a hackernoon](https://hackernoon.com/the-dark-factory-pattern-moving-from-ai-assisted-to-fully-autonomous-coding).
For those unfamiliar, a "Dark Factory" is a term for factories that have no lights because humans are not inside them, and
completely operate in the dark as automation and machines run them.

Professionally, the software engineers (that still have jobs and weren't laid off) I speak to have varying skills in automating
their work and producing their own Dark Factories. Two issues come up:

### Cost

The idea of having autonomous agents constantly running sounds great, but don't let influencers judge you and think less of you
for not having this. The reality is it costs money. Many of the major corporations that are [promoting](https://finance.yahoo.com/technology/ai/articles/robinhood-ceo-wants-every-employee-170005598.html) this style of engineering have billions of dollars
of budget. They can take the risk of agents generating code and Pull Requests 24/7 with a token budget that matches some states.

It's extremely likely you or your company cannot afford that.

### Social Skills

At the expense of my credibility with computer science graduates and professional engineers, I'm sorry.

*Software engineers don't know how to be social.*

If you don't believe this, take them to a bar and ask them to get a phone number from anyone. The skills of computer science and software
engineering focus on remembering patterns and applying them in programming languages. Many work their way up to be "whiteboard" engineers
where the skill is to write complex systems logic using graphs.

This is great, but mostly irrelevant today. What is needed is more "product/project management. This is a different skill than social skills,
and requires a new set of tools, and practice!

If you're building a product, it needs to be end to end. You need to be able to:
- Talk to customers and ask directly what they need.
- Know how what they need fits into the constraints of your system.
- How to judge complexity to determine how many resources are needed.
- Collecting feedback from customers to make adjustments.

Specifically, it's not an accident that the "Dark Factory" theory is a *factory*. Factories build *products*. Software engineers have
historically learned techniques in measurement, testing, and developing features, but an end to end product needs to merge atoms into
a thing that's more than the sum of it's parts.

# What I've Been Doing To Scale With AI

With [The Rx OS](https://www.therxos.com/), I brought in a micro-factory within budget. I wouldn't say I'm running 10000 agents at a time
because we don't have the budget, but it's comparable to a minimum-viable Dark Factory.

First, I use a [third party harness](https://hermesagent.com/) that can check issues and automate reading and executing issues. This also
connects to various devices so I can check work and setup cron tasks. I don't automate 3x a day, but I do once. My local agent
picks up tasks, works on them, and opens pull requests.

Second, I built a knowledgebase. The code is information about the product, but the tacit knowledge of why features are created and their specs
live in a place where a working agent can pull information from. What's important is your agents need a "backbone" of relevant context for features to understand the why. Collecting and generating that is now the job of the engineer, who needs social skills to blend business
requirements, customer needs, and feedback.

Third, I focus more on the backbone. Some people say type theory is defining "Nouns", but I go further with "actions". This is where typescript
and [Effect.js](https://effect.website/) come in. The choice of programming language and tooling is important for specification writing, since
an imperative language means you have to specify in full what a function does. Instead, I focus on declarative style. I want to write at a high
level what the code should look like, and be descriptive rather than imperative. This means I make the nouns, actions, and can define
tests on how functions should behave. The low level details are what AI writes and I check it. If you create the right type theoretic contraints
on the system, this process is easier as agents typically follow them.

Last, I focus on delivery beyond merging the Pull Request. Once the agents are done and the code is setup, software engineers should be in
charge of determining if this is what customers wanted. For larger scale companies, this comes with expensive systems for A/B testing and
measuring lift for KPIs. For us, it means reviewing with customers. Calling them directly and demoing the product. Sometimes the feedback
isn't good, but this is now the job of engineers. Hiding behind dashboards is a luxury that only Facebook and other companies can afford.
Engineers at smaller companies are told to handle multiple agent workflows, and we can already tell the lack of operational skills at these
companies means the agents work on things that people don't want or the product breaks in production. AI means you deliver faster, but
it also means your product management of a failed delivery is on the software engineer.

Once those were in place, I have a minimal Dark Factory. For AI, I have multiple agents with various models for the task. I find Minimax is great at coding, Beam is great for UI, DeepSeek for management and research, and I get to mix and match depending on what models are
available. Every day I work on writing issues, researching bugs, and communicating what needs to be done and how. I just manage the agents.

Once the system is in place, code descriptions map directly to existing schemas and actions. A patch is just pointed out, and a requirement that needs an outcome to be updated is easy to describe.

Specification in, work done, feature released. The point about my Dark Factory is mainly about how you probably don't need a $1000 a month
Anthropic account, an agent orchestration layer, and a paid tool to manage issues. It can be ran with any computer that has cron jobs. All you
need is good prompts, well defined skills, a knowledgebase, and writing skill.

# More Responsibilities, So What?

Personally, I find this easy. It takes a while to shift your thinking that success does not mean memorizing Code Complete or improving your
score on HackerRank. It actually means the software engineer needs to be the product owner. Where I think engineers are having issues is adapting
out of the IDE, having social skills, and generating products.

This is hard! If this was easy every vibecoder would be a billionaire!

This is also necessary for the industry. The years of engineers hiding in cubicles with headphones isn't over, but it does need to be
reduced for the industry to deliver. Every business needs a Dark Factory to maintain speed and compete, but the engineers also need
to adapt to working on products and not pull requests.
