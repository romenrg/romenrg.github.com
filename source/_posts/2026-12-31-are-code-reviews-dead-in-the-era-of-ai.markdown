---
layout: post
title: "Are Code Reviews Dead in the Era of AI?"
date: 2026-12-31 12:02
updated: 2026-12-31 12:10
comments: true
categories: [Software Development, Management]
description: "AI coding agents are generating more code than humans can review. Should Software Engineers shift from reviewing source code to reviewing intent, specifications and evidence of correctness?"
keywords: AI code review, agentic coding, software engineering, developer productivity, prompt engineering, spec-driven development, AI-generated code, collective code ownership, software quality
twitterimg: "/images/are-code-reviews-dead-cover.jpg"
---
*Code is cheap. Engineering judgment isn't.*

Last year, I wrote about how [AI agents were changing the way I build software](https://www.romenrg.com/blog/2025/12/25/vibe-coding-vs-prompt-engineering-ai-and-the-future-of-software-development/), and why I saw them as a way to amplify the skills, judgment, and context of Software Engineers.

One year later, I'm even more convinced of their potential. But, I'm also increasingly aware of some of the less obvious consequences of their adoption. One example being the impact in Code Reviews.

<img src="/images/are-code-reviews-dead-cover.jpg" alt="A Software Engineer facing a stream of AI-generated code changes" />

In May, [Fran Reyes](https://x.com/fran_reyes) and I hosted a discussion at Agile & Craftsmanship Canarias titled [Code Reviews: The Good, The Bad, and The AIgly](https://youtu.be/UHa7JZQZbSM) (also see the [slides](https://docs.google.com/presentation/d/1V3cD3Z21Xkqw5nOutL3dGsPHv00_-PNfmvkIrluRtMM)). We revisited the purpose of Code Reviews and how their role might evolve. And now, almost eight months later, I find many of the questions we raised even more relevant.

Are Code Reviews, as we know them, still relevant? Or are we trying to preserve a practice conceived under assumptions that no longer hold?

<!-- More -->

At [Turo](https://turo.com/), I'm seeing some of the scenarios we were discussing back then: many more Pull Requests (PRs) get created per day, some are considerably larger (or more complex) than before; and increasingly capable AI agents end up reviewing the work produced by other AI agents, while human reviewers often feel overwhelmed by the or simply delegate their review efforts on those bot reviewers.

Somewhat ironically, we are relying on AI to address a problem that the adoption of AI itself has contributed to creating.


## The Code Review Bottleneck

Two years ago, in my article [On Software Engineers' Productivity: Beyond Misleading Metrics](https://www.romenrg.com/blog/2024/12/31/on-software-engineers-productivity-beyond-misleading-metrics/), I argued against some of the traditional approaches to measuring the productivity of Software Engineers, particularly those based on the amount of code they produce.

If the number of lines of code written was already a questionable productivity metric back then, what does it tell us today?

Historically, an experienced engineer could often review a change in a fraction of the time it took another engineer to implement it. That assumption is increasingly being challenged.

Nowadays, a Software Engineer can instruct an AI agent to implement a relatively complex feature, go for a coffee, and come back to a PR containing changes across dozens of files. The engineer expected to review that PR, however, may still need a considerable amount of time to understand the implications of those changes.

And, of course, that engineer is likely generating PRs of their own in parallel.

Producing code has become remarkably cheap. Understanding it, on the other hand, hasn't necessarily become proportionally cheaper.

During our talk, we debated [whether the problem was the size or the number of changes](https://youtu.be/UHa7JZQZbSM?t=7202). I think it's both. Smaller PRs reduce the cognitive load of each review, but they don't necessarily solve the problem if there are many more of them.

<img src="/images/code-review-bottleneck.png" alt="Conceptual comparison of a traditional development workflow and an AI-assisted workflow, showing how faster code generation can create a queue at the review stage" />

As Addy Osmani discusses in his article on [Agentic Code Review](https://addyosmani.com/blog/agentic-code-review/), the relative difficulty of producing code and establishing whether we can trust it has changed. Gergely Orosz has also explored [how engineering organizations are adapting their Code Review practices](https://newsletter.pragmaticengineer.com/p/what-is-happening-with-code-reviews) to this increase in the volume of code being produced.

From an economic perspective, I find this particularly interesting. We've reduced the cost for individual engineers to generate work for other engineers. An engineer might perceive a substantial improvement in their own productivity while inadvertently increasing the workload of the rest of the team.

Are we actually becoming more productive as Software Engineering teams? Or are we, at least in some cases, simply moving the bottleneck elsewhere?

## When AI Reviews AI

Last year I advocated using AI agents as first-pass reviewers, freeing up humans to focus on architecture, intent and risk. I still think there's considerable value in that approach.

However, consider an increasingly plausible scenario:

1. A Software Engineer instructs an AI agent to implement a feature.
2. The agent creates a PR.
3. Another AI agent reviews the PR and provides feedback.
4. The original agent addresses that feedback.
5. The human reviewer, seeing that the tests pass and that the automated review comments have been addressed, approves the PR.

How much value did the human reviewer actually provide in this process? And would the outcome have been any different had we removed the human reviewer from the equation altogether?

I'm not suggesting that AI agents shouldn't review code produced by other AI agents. On the contrary, there is value in having different agents examine a solution with different contexts and responsibilities.

However, as we discussed in May, there is a [potential bias introduced by an AI review](https://youtu.be/UHa7JZQZbSM?t=6524). Humans would then find it quite natural to focus on the parts of a change the agent has already highlighted.

Two reviewers don't necessarily provide two independent assessments. What if the AI reviewer has overlooked a fundamental problem and, by framing the review for us, makes us less likely to notice it ourselves?

What I question now, to some degree, is the value of retaining a human approval step when that approval might be little more than a formality.

**Having a human in the loop doesn't necessarily imply that meaningful human judgment is being exercised.**

## Why Do We Review Code, Anyway?

In his [The End of Code Review: Coding Agents Supersede Human Inspection](https://arxiv.org/abs/2606.13175) position paper, Martin Monperrus argues that traditional human Code Reviews are no longer a necessary component of a software quality pipeline, on the premise that coding agents can fulfill their objectives more efficiently.

It's a provocative position. It also brings me back to one of the first questions we posed in our discussion in May: why do we review code in the first place?

First, let's distinguish between Code Reviews and Pull Request Reviews. We often use both terms interchangeably, but reviewing each other's work doesn't have to be asynchronous, or happen after implementation. Pair Programming, for instance, enables continuous, synchronous review.

As a big advocate of [asynchronous work](https://www.romenrg.com/blog/2022/12/31/its-not-remote-work-async-work-is-the-real-paradigm-shift/) these days, I appreciate the PR-based model. But it's only one way to achieve the objectives of peer review.

Throughout my career, I've come to appreciate Code Reviews for a number of reasons beyond detecting bugs:

- Challenging implementation and architectural decisions.
- Ensuring consistency across a codebase.
- Sharing knowledge about different parts of a system.
- Mentoring other Software Engineers.
- Promoting collective code ownership.

Reviewing someone else's code exposes us to parts of the system we might not otherwise interact with, alternative approaches to solving problems, and occasionally flaws in our own reasoning. If we delegate all Code Reviews to AI, we might achieve some of their original objectives while sacrificing others.

This is particularly relevant to the notion of *comprehension debt*, discussed by Addy Osmani in [The 80% Problem in Agentic Coding](https://addyosmani.com/blog/the-80-problem-in-agentic-coding/): we can accumulate working code faster than we develop an understanding of it.

But there is an assumption underlying that concern that I think deserves to be challenged.

Do we actually need to understand all that code?

## From Code Reviews to Prompt Reviews

[One of the scenarios I brought up during our discussion in May](https://youtu.be/UHa7JZQZbSM?t=6601) was that of engineers including the prompts they had used to generate code in the PR descriptions, and human reviewers approving the prompts rather than inspecting the resulting code (which was being reviewed by an AI agent).

I find this approach particularly interesting.

In many cases, these are the questions I'm most interested in as a reviewer:

- What problem are we trying to solve?
- What assumptions are we making?
- Why have we chosen this particular approach over the alternatives?
- What constraints do we need to respect?
- How does this change fit into the broader architecture?

By the time a PR is created, many of these decisions have already been made.

Wouldn't it make more sense to have some of those discussions *before* generating the code?

We've done this for decades through design documents, RFCs, ADRs, etc. What's changing is the relative cost of implementation, and therefore when such discussions make economic sense.

There are already some interesting developments in this area, including [Spec-Driven Development](https://martinfowler.com/articles/exploring-gen-ai/sdd-3-tools.html), and the [Structured-Prompt-Driven Development](https://www.martinfowler.com/articles/structured-prompt-driven/) approach that Wei Zhang describes, in which Thoughtworks teams treat structured prompts as version-controlled engineering artifacts.

That being said, reviewing prompts exclusively has its limitations. The same prompt can result in different implementations, depending on the agent, its context, its tools and the decisions it makes along the way.

Knowing what we asked an agent to do doesn't establish that it actually did it.

Perhaps what we should be reviewing is a more comprehensive, persistent representation of our intent: a specification, accompanied by evidence that the implementation satisfies it.

There is also a middle ground between the traditional approach and the one where we never read the generated code. [Towards the end of the session in May](https://youtu.be/UHa7JZQZbSM?t=8888), we discussed an iterative approach in which engineers review a specification, generate an implementation, challenge decisions made by the agent, and update the code *and* the specification as they learn more about the problem.

We can already reduce the cognitive load on reviewers by focusing on the decisions that matter, without necessarily giving up code inspection.

An interesting counterargument from the discussion: sufficiently detailed specifications can be longer than the code they produce. If we end up describing the whole implementation in a less precise language, have we gained much? The value of a specification lies in capturing intent and constraints without unnecessarily prescribing implementation details.

## Should We Start Treating Code as a Black Box?

Throughout the history of Software Engineering, we've progressively increased the level of abstraction at which we operate.

Most of us don't review the assembly code generated by our compilers. Similarly, when we use a third-party library, interact with a database, or consume an external API, we don't normally need to understand their internal implementations.

We care about their behavior, their interfaces, their guarantees and their limitations.

We effectively treat them as *black boxes*.

Could we eventually start treating our own source code in a similar manner?

Imagine a relatively self-contained software component for which we have:

- A well-defined interface and specification of its expected behavior.
- Explicit constraints regarding security, performance, reliability, etc.
- A comprehensive set of independently defined tests and other verification mechanisms.
- Sufficient observability to understand its behavior in production.

<img src="/images/code-as-a-black-box.png" alt="An AI-generated implementation treated as a black box, governed by a specification and independently verified against its expected behavior and constraints" />

If an AI agent can generate an implementation that satisfies those requirements, to what extent do we actually care about the specifics of that implementation?

And if another agent can subsequently generate a completely different implementation that satisfies those very same requirements, would we necessarily consider that a problem?

We [debated a similar analogy in May](https://youtu.be/UHa7JZQZbSM?t=6800): could natural language become the next level of abstraction at which we build software?

There is an important difference, though. Compilers translate programs with defined language semantics; AI agents interpret potentially ambiguous and incomplete instructions. Passing tests alone can't establish that a specification is complete, or that the implementation has no undesirable behaviors. We'd need to be considerably better at expressing and verifying our requirements.

## Understanding the Code vs Understanding the System

An engineer might not need to understand the implementation details of a service's caching mechanism. They should, however, understand its implications in terms of data consistency.

Similarly, an engineer might not need to know how a payment processing component is implemented, but should understand its guarantees regarding idempotency, what happens when a payment fails halfway through the process, and how the system recovers from such a failure.

My concern is not necessarily that engineers might understand fewer lines of code in the future, but that they might understand less about the systems they are responsible for.

These are two very different things.

Treating a component as a black box implies being able to reason about it without knowing its internals. If the only place where important business rules are captured is within an implementation that nobody understands, we haven't increased our level of abstraction. We've simply lost knowledge about our system.

And, for now at least, we still need engineers who can go beneath those abstractions when things don't behave as expected.

How do we ensure that the next generation of Software Engineers develops those skills if they spend considerably less time writing and reviewing code? It's another question we raised in May, and one I don't think we have a good answer to yet.

## Could Source Code Become a Disposable Artifact?

As I discussed a few years ago in my article on [Software Projects vs Software Products](https://www.romenrg.com/blog/2020/12/30/software-projects-vs-software-products/), software products are continuously evolving entities. The ability to accommodate change is fundamental to their long-term success.

But what happens if, in certain contexts, the cost of replacing an implementation becomes substantially lower than the cost of maintaining it?

Could the most valuable assets of a software company eventually become its accumulated domain knowledge, its specifications, its architectural decisions, and the mechanisms it has established to verify the behavior of its software?

This would have interesting implications for our understanding of *Technical Debt*. Some forms of debt might become less relevant if replacing an implementation becomes sufficiently cheap. Others, particularly those related to architecture, data models and poorly understood business requirements, could become even more consequential.

Giuseppe Destefanis and Daniel Graziotin explore a similar idea in their recent position paper, [Nobody Reads the Code Anymore. Time for Software Engineering!](https://arxiv.org/abs/2612.26924), proposing a shift away from human inspection of code towards requirements, risk and independent verification.

The difficulty, of course, is not just regenerating code. It is establishing that the new implementation is an adequate replacement for the existing one, including all the undocumented behaviors that users and other systems may have come to rely on.

## Rethinking Code Reviews

I don't think most Software Engineering organizations are ready to abandon human Code Reviews. However, I would like to see us experimenting with the following:

- **Review intent earlier.** Challenge requirements, assumptions and proposed solutions before generating the implementation, when the nature of the change warrants it. Keep the relevant specifications and code in sync as the solution evolves.
- **Verify independently.** An agent that generates both an implementation and its tests might produce two artifacts that reflect the same misunderstanding. We need verification mechanisms grounded in independently established requirements and protected from inappropriate changes. The recent article [Tests as Data](https://martinfowler.com/articles/tests-as-data.html) illustrates an interesting approach to this problem.
- **Apply scrutiny in proportion to risk.** A mechanical refactoring in an isolated component and a change to authorization logic shouldn't necessarily go through the same review process. And where an independent human assessment is warranted, consider having the human reviewer form an initial judgment before looking at the AI review.
- **Keep changes reviewable.** As long as we expect our colleagues to review our code, we have a responsibility to make that process manageable for them. That means caring about the size of individual PRs as well as the total amount of work we are asking others to review.
- **Preserve collective understanding.** If reviewing each other's code stops being one of the main mechanisms through which engineers learn about their systems, we need to deliberately share that knowledge in other ways, through design discussions, documentation, pairing, etc.

<img src="/images/from-code-review-to-engineering-review.png" alt="A potential evolution of the review workflow, with human review of intent and evidence, automated verification and additional implementation review when warranted by risk" />

Ironically, some practices that might enable us to move away from traditional Code Reviews have been around for decades: Design by Contract, Test-Driven Development, Property-Based Testing, etc. Perhaps AI will make them considerably more economically viable.

## So… Are Code Reviews Dead?

Not quite. At least, not yet.

But the decline of asynchronous PR reviews, the decline of human source code inspection, and the decline of peer review itself are three very different things. I don't expect the first two necessarily to imply the third.

As I argued in [What Makes a Great Software Engineer](https://www.romenrg.com/blog/2018/12/29/what-makes-a-great-software-engineer/) long before AI agents, many of the skills that make us good at our jobs transcend the particular technologies we work with. I suspect this will prove especially relevant over the next few years.

Could source code, as we know it today, eventually become what assembly code is to most of us? I don't know. And I suspect the answer will differ substantially depending on the type of software we are building.

What I do believe, however, is that as writing code becomes cheaper, engineering judgment (deciding what to build, what guarantees it should provide, and how to verify them) becomes increasingly valuable.

Perhaps the question we should be asking ourselves is not how to review more code, but whether _code_ is still the right thing for us to review.

