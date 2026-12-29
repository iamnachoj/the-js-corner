---
title: "A philosophy for building software"
date: "2026-12-29"
image: "a-philosophy-for-building-software.png"
excerpt: "What makes someone a good software developer? this question is becoming increasingly important in the age of artificial intelligence."
isFeatured: false
---

# The Pragmatic Developer
### A philosophy for building software — and building yourself in the age of AI

*Inspired by Chapter 1 of The Pragmatic Programmer, by Andrew Hunt and David Thomas.*

---

## Introduction: More than writing code

Let's start with a simple question.

**What makes someone a good software developer?**

Is it the number of programming languages they know? Their ability to solve complex algorithms? Their knowledge of frameworks, architectures and design patterns? Perhaps the number of years they've spent in the industry?

These things certainly matter. But they don't tell the whole story.

A truly good developer is not simply someone who knows how to write code. It is someone who takes responsibility for the things they build, understands the environment in which they work, continuously improves their knowledge and actively looks for ways to make things better.

Being a developer is not a passive occupation. You are not merely there to receive requirements, translate them into code and move on to the next ticket.

You are a professional problem solver.

And this distinction is becoming increasingly important in the age of artificial intelligence.

Today, an AI coding assistant can write a React component, generate an API endpoint, suggest a database schema, write tests, investigate bugs and even operate across an entire repository.

The cost of producing code is decreasing.

But does that mean the value of a developer is decreasing?

Not necessarily. It means the nature of the value is changing.

When writing code becomes easier, understanding what should be built, why it should be built, whether the solution is correct and how it fits into the larger system becomes even more important.

**The future belongs not necessarily to those who write the most code, but to those who can consistently make the best engineering decisions.**

Let's explore the principles that should guide that mindset.

---

## 1. Take responsibility

**Own your work. Own your decisions. Own your mistakes.**

One of the most important qualities of a professional is the ability to take responsibility.

Things will go wrong. You will make mistakes, underestimate tasks, misunderstand requirements and occasionally introduce bugs into production.

That's inevitable.

What distinguishes a professional is not the absence of mistakes, but how they respond when things happen.

Instead of looking for someone to blame, look for a solution.

Instead of hiding a problem, communicate it.

Instead of pretending to understand something you don't, acknowledge the knowledge gap and take the initiative to close it.

This becomes particularly important when working with AI.

Imagine asking an AI agent to implement a new authentication flow. It modifies several files, introduces a dependency, updates the middleware and produces what looks like a perfectly reasonable implementation.

You review the diff superficially, the application compiles, and you merge it.

A few days later, you discover that an important authorization check was missing.

Can you blame the AI?

No. You were responsible for shipping that code.

AI can assist with implementation, but it doesn't assume professional accountability on your behalf.

A pragmatic developer uses AI to accelerate work, but remains responsible for understanding and validating the result.

There is a fundamental difference between saying:

*"The AI generated this code, so I assumed it was correct."*

And saying:

*"I used AI to accelerate the implementation. I reviewed the changes, checked the relevant security assumptions and verified the behaviour."*

The second person demonstrates ownership.

This doesn't mean manually inspecting every character of every generated file. It means understanding the implications of the changes and having sufficient evidence that they work.

**Delegate the work, not the responsibility.**

---

## 2. Don't live with broken windows

**Small problems become big problems when everyone learns to ignore them.**

Imagine walking down a street and noticing a building with a broken window.

Nobody fixes it.

A few days later, another window gets broken. Then some rubbish appears outside. Eventually, the building starts looking abandoned.

The broken windows theory suggests that visible signs of neglect encourage further neglect.

The same thing happens in software.

Perhaps you encounter a component with confusing logic. A function with an enormous number of responsibilities. A deprecated dependency nobody wants to touch. A workaround that has been there for years.

You might think:

*"It's not my responsibility. I'll leave it as it is."*

But this is how technical environments gradually deteriorate.

And AI introduces an interesting new version of this problem.

Imagine an agent generating hundreds of lines of code to implement a feature. It works, but the implementation introduces unnecessary abstractions, duplicates existing functionality and creates three different ways of handling the same state.

Because the feature works, nobody questions the implementation.

Now imagine repeating this process across dozens of features.

You might end up with a codebase that grows incredibly quickly but becomes increasingly difficult to understand.

AI can make it easier to produce code, but producing more code is not the same as improving software.

In fact, the ability to generate code cheaply makes discipline even more important.

Use AI to identify duplicated logic, simplify components, improve documentation or investigate technical debt. But don't let it introduce unnecessary complexity simply because it can.

Develop the habit of fixing small things when you encounter them.

Improve a variable name. Remove unnecessary complexity. Add a missing test. Simplify a function.

Leave things a little better than you found them.

**Never underestimate the cumulative impact of small improvements. Especially when the cost of generating bad code has become so low.**

---

## 3. Be a catalyst for change

**Don't wait for the environment to improve. Help it improve.**

Every organisation has established habits, conventions and ways of working.

Some are good. Others exist simply because nobody has questioned them in years.

As a developer, you will inevitably encounter situations where you believe something could be done better.

Perhaps the team has a repetitive manual process. Maybe documentation is scattered across different places. Perhaps a small architectural improvement could make everyone's lives easier.

You don't always need a meeting, a proposal or management approval to explore an idea.

Sometimes you can simply build a prototype.

Demonstrate the improvement. Show people what is possible. Make the benefits tangible.

AI makes this approach particularly powerful.

Imagine your team spends several hours every sprint manually checking whether components in the design system follow certain conventions.

You could explore building a small AI-assisted workflow that analyses the repository, identifies inconsistencies and generates suggestions.

Or perhaps onboarding a new developer is difficult because nobody has a complete picture of how the application works.

You could experiment with an agent that maps the repository, identifies important modules and generates an initial architecture overview.

You don't necessarily need to convince everyone beforehand.

Build something small. Demonstrate its value. Gather feedback.

However, remember that introducing AI into a workflow is not automatically an improvement. Consider reliability, privacy, security and maintenance costs.

The point is not to introduce AI everywhere.

The point is to remain curious about better ways of working.

**Be someone who creates momentum, not someone who waits for it.**

---

## 4. Remember the big picture

**Don't become so focused on your immediate tasks that you stop seeing what's happening around you.**

There's an old metaphor about a frog sitting in a pot of water.

If the water is heated gradually, the frog supposedly doesn't notice the change until it's too late.

The lesson is simple: gradual deterioration can be difficult to recognise when you're immersed in it.

Software teams can experience the same phenomenon.

Perhaps the application becomes slightly slower every few months. Perhaps the codebase gets a little more complicated with every new feature. Maybe communication between teams gradually deteriorates.

Individually, each change seems insignificant.

Collectively, they can create a serious problem.

AI introduces another reason to maintain perspective.

Imagine asking an AI agent to optimise a particular React component.

It successfully reduces the number of renders and simplifies the implementation.

But perhaps the component was never the real performance bottleneck. Maybe the problem was an inefficient API request, a poor caching strategy or an unnecessarily large payload.

The agent solved the immediate technical problem without necessarily solving the actual product problem.

This is why understanding the broader system matters.

You need to understand how the frontend interacts with the backend, how data moves through the application, how infrastructure supports the product and how individual technical decisions affect the overall experience.

AI can help you investigate these things, but you need enough knowledge to ask the right questions.

Ask yourself:

- Why are we building this feature?
- Who actually uses it?
- How does this component interact with the rest of the application?
- Are we solving the underlying problem or just treating a symptom?
- What consequences might this decision have in six months?
- Is the AI proposing a solution that makes sense for our actual architecture?

**A good developer understands the code. A great developer understands the system in which that code lives.**

---

## 5. Make quality a personal requirement

**Quality is not something you add at the end. It's something you consider from the beginning.**

There is a temptation in software development to treat quality as a luxury.

Something we will address when we have more time.

Something we can improve in the next sprint.

Something that can wait until the product is more mature.

But quality isn't simply about writing elegant code or achieving perfect architecture.

It's about building something that serves its purpose reliably, sustainably and appropriately.

AI makes this principle particularly interesting.

Consider a typical development workflow.

You ask an AI assistant to implement a feature. It generates the code, writes unit tests and perhaps even suggests some edge cases.

Everything passes.

Should you assume the feature is correct?

Absolutely not.

A test can pass while testing the wrong thing. AI can generate tests that simply confirm its own implementation rather than verify the actual business requirement.

For example, imagine implementing a checkout flow.

The AI generates a function that calculates the final price and creates tests based on its interpretation of the pricing rules.

All tests pass.

But what if it misunderstood how discounts interact with taxes?

The implementation might be internally consistent and still be completely wrong.

This is why quality requires independent thinking.

Understand the expected behaviour before implementation. Define meaningful acceptance criteria. Test edge cases. Verify integrations. Check performance and security.

And remember that AI-generated code should be evaluated using the same engineering standards as human-written code.

There is also an important distinction between delivering something that is good enough and delivering something carelessly.

One is a professional decision. The other is negligence.

Take pride in your work, even when nobody is watching.

**AI can help you produce a solution. It cannot decide whether that solution is good enough for your users.**

---

## 6. Invest continuously in your knowledge

**Your knowledge is your professional capital. Treat it as an investment portfolio.**

Technology moves incredibly quickly.

Languages evolve, frameworks emerge, tools become obsolete and entirely new ways of building software appear.

Something that is considered essential today might be irrelevant in five years.

This means that your existing knowledge has a limited shelf life if you never update it.

The Pragmatic Programmer compares professional knowledge to a financial investment portfolio.

It's a particularly useful analogy.

A good investment portfolio requires regular contributions, diversification and periodic reassessment.

Your technical knowledge should work in the same way.

### Invest regularly

Don't wait until you need a new job or a new technology to start learning.

Small, consistent investments compound over time.

### Diversify

Don't put all your knowledge into one framework or programming language.

Understand the fundamentals behind the tools you use. Explore databases, networking, operating systems, architecture, security and the broader principles of computer science.

### Explore new areas

Learn something outside your immediate responsibilities. Read about a different programming paradigm. Experiment with another language. Understand how infrastructure works.

### Review your portfolio

Periodically ask yourself:

- What have I learned recently?
- What areas of my knowledge are becoming outdated?
- What important fundamentals do I still not understand?
- Which skills would make me more valuable in the future?

Now, how does AI change this principle?

It changes both what you need to learn and how you can learn it.

You can now ask an AI assistant to explain an unfamiliar codebase, compare two architectural approaches, walk you through a networking concept or challenge your understanding of a particular design pattern.

You can use it almost like a personal tutor.

But there's a trap.

If you constantly ask AI to solve problems for you without understanding its answers, you might become faster at completing tasks while remaining at exactly the same level of technical understanding.

You might know how to ask for a database migration without understanding database migrations.

You might generate a Docker configuration without understanding containers.

You might build an authentication flow without understanding sessions, tokens or authorization.

This creates a dangerous illusion of competence.

A better approach is to use AI to deepen your understanding, not bypass it.

For example:

1. Ask AI to explain an unfamiliar concept.
2. Ask it to give you a practical example.
3. Try implementing it yourself.
4. Ask it to review your implementation.
5. Challenge its explanation and investigate anything you don't understand.

Don't just consume answers. Build mental models.

And don't neglect the fundamentals. They are what allow you to evaluate AI-generated solutions in the first place.

**The most valuable skill in an industry that constantly changes is the ability to learn, unlearn and learn again.**

---

## 7. Communicate effectively

**Being technically competent is not enough if you cannot communicate your ideas.**

Software development is a collaborative activity.

You work with designers, product managers, other developers, stakeholders and users.

Your ability to communicate affects almost every aspect of your work.

You might have designed an excellent technical solution, but if you cannot explain why it's necessary, others might not understand its value.

You might identify an important risk, but if you fail to communicate it clearly, the team might make a poor decision.

Communication is therefore not a secondary skill. It's part of being a good engineer.

And as AI takes on more implementation work, communication becomes even more important.

Think about how you interact with an AI coding agent.

The quality of its output depends heavily on the quality of the context and instructions you provide.

A vague instruction such as:

*"Build a user dashboard."*

Leaves enormous room for interpretation.

A much better instruction explains:

- The purpose of the feature.
- The existing architecture.
- The relevant components and conventions.
- The expected behaviour.
- The constraints and edge cases.
- How success should be verified.

In other words, working effectively with AI requires you to articulate problems clearly.

And this skill transfers directly to working with other people.

The ability to define requirements, explain constraints, communicate architectural decisions and give constructive feedback is becoming increasingly valuable.

Imagine a developer who can use an AI agent to implement a feature in two hours, but cannot explain the architectural decisions behind it to the rest of the team.

Compare that with someone who understands the requirements, communicates the solution, delegates implementation effectively and presents the trade-offs clearly.

The second developer brings much more than implementation speed.

Learn to explain complex ideas simply.

Write documentation that people can actually understand.

Ask questions when requirements are unclear.

Listen carefully before proposing solutions.

And remember that communication is not just about speaking. It's also about making your work visible.

**Your technical knowledge creates value. Your ability to communicate that knowledge multiplies it.**

---

# 8. The new pragmatic developer: Working alongside AI

There is one additional principle worth considering in today's environment.

AI is not just another tool in your development environment. It is changing how work is organised.

Historically, a developer would receive a requirement, investigate the codebase, design a solution, write the code, test it and submit a pull request.

Today, parts of this process can be delegated to AI agents.

You can ask an agent to investigate a bug, propose a plan, modify multiple files, execute tests and prepare a pull request.

This changes the developer's role.

Instead of personally performing every implementation step, you increasingly coordinate, direct and supervise work.

But this introduces a new responsibility: knowing what to delegate and how to verify it.

Consider these practical habits.

### Understand before delegating

Don't ask an agent to implement something you haven't understood at all.

At the very least, understand the problem, the expected behaviour and the constraints.

You don't need to know every implementation detail in advance, but you should know what a successful result looks like.

### Ask for a plan before asking for code

For non-trivial tasks, ask the agent to investigate the codebase and propose an implementation plan first.

Review the plan.

Challenge its assumptions.

Identify missing edge cases.

Then allow implementation to proceed.

This is often much more effective than immediately asking for a large change.

### Give agents bounded tasks

Avoid giving an agent unrestricted responsibility for an entire product feature when a smaller, well-defined task would suffice.

Break complex work into manageable pieces.

Use clear acceptance criteria and limit unnecessary changes.

### Verify independently

Don't rely exclusively on the agent's own assessment of its work.

Run tests. Inspect the diff. Check the behaviour. Review security implications.

An agent that says all tests passed is providing useful information, not a guarantee of correctness.

### Keep your work reversible

Use version control, small commits, isolated branches and clear checkpoints.

Be particularly careful when agents can execute shell commands, modify configuration, access external services or perform destructive operations.

Give them only the permissions they need.

### Never outsource your understanding

This might be the most important point.

If an agent generates a complex implementation and you cannot explain what it does, you have introduced something into your codebase that you don't fully understand.

Over time, this creates what we might call *comprehension debt*.

The code exists. The feature works. But the team's understanding of the system hasn't grown alongside the code.

That debt eventually becomes expensive.

Use AI to increase your capabilities, not to disconnect yourself from the systems you build.

---

# Final thoughts: The pragmatic mindset

If there is one overarching lesson from these principles, it is that becoming a good developer requires much more than accumulating technical skills.

It requires developing a particular attitude towards your work.

Take responsibility instead of making excuses.

Improve things instead of tolerating deterioration.

Create change instead of waiting for it.

Look beyond your immediate tasks.

Care about quality without becoming obsessed with perfection.

Invest in your knowledge continuously.

Communicate effectively.

And learn to use AI as a powerful collaborator without surrendering your professional judgement.

The technology will continue changing.

The tools we use today might look completely different in five years. Some implementation tasks that currently require hours of work might eventually take minutes.

But understanding problems, making sound decisions, recognising trade-offs, designing reliable systems and taking responsibility for outcomes will remain fundamental.

Perhaps the biggest mistake a developer can make today is to define their professional value by how much code they can personally produce.

Code production is becoming increasingly accessible.

**Engineering judgement is what allows us to turn that production into valuable software.**

Don't aim to become someone who simply knows how to use today's tools.

Aim to become someone who can understand, adapt, solve problems and build valuable things regardless of which tools tomorrow brings.

That's the kind of developer worth becoming.

---

# Periodic self-reflection

*Come back to these questions every few months. Your answers should change as you grow.*

1. Am I taking genuine ownership of my work, or simply completing assigned tasks?
2. What broken windows have I been tolerating in my environment?
3. When was the last time I introduced a positive change without being asked?
4. Do I understand the bigger picture behind the things I'm building?
5. Am I making conscious decisions about quality and technical compromises?
6. What have I learned recently that will still be valuable in five years?
7. Am I becoming better at explaining my ideas and helping others understand them?
8. Am I using AI to deepen my understanding or simply to avoid thinking?
9. Can I explain and defend the code that AI helps me produce?
10. Am I becoming a better engineer, or simply becoming faster at producing code?

*Remember: the objective isn't to compete with AI at writing code. It's to become the kind of professional who knows what to build, why it matters and how to build it well.*
