<p align="center">
  <img src="assets/banner.svg" alt="Cyril André — Understand. Build. Validate." width="100%">
</p>

<p align="center"><strong>Software Architect · Engineering Lead · AI-assisted Software Engineering</strong><br>
Brussels, Belgium · Founder of <a href="https://lilarisz.be">Lilarisz</a></p>

## About me

I'm a hands-on software architect and engineering leader with around **30 years of experience** designing, building, modernizing, and delivering software. My work spans business discovery, architecture, engineering leadership, and hands-on development.

**Software engineering is about solving problems, not producing lines of code.**

I'm exploring how AI changes software engineering beyond code generation: understanding intent, coordinating implementation, validating outcomes, and keeping humans accountable.

## What I'm building & exploring

### Korvany — From human intent to actionable requirements

An exploration of **AI-assisted requirements engineering**: turning ambiguous ideas into structured, validated requirements through conversation, knowledge modeling, and explicit human decisions.

*Can AI help us understand what should be built before we start building it?*

### Local Agentic Development — An autonomous development team on a Mac

An experimental **local-first** development environment with open-weight models on Apple Silicon and **no automatic cloud fallback**.

The working foundation includes LM Studio + MLX, OpenCode, Spec Kit, LiteLLM and Langfuse, with a reversible installer. A local Kanban board is the first implementation pilot.

A working **TDD orchestrator** now drives the local agents. Work runs in batches of at most 5 tasks, each in a fresh session, because long sessions degraded and looped. A tester agent writes failing tests first (**RED**); the tests are then frozen by sha256 fingerprint; a developer agent makes them pass (**GREEN**). Barriers are checked by code, not by the model: file scope, frozen tests unchanged, test results, and the task checklist. Each phase allows up to 3 attempts; after that the diff is saved, the working copy restored, and a human decides. Commits stay local, with no automatic push or merge, and no automatic cloud fallback: going to the cloud requires explicit human approval.

*How far can autonomous software development go with local models while keeping human checkpoints?*

### CRAP4CSharp & CRAP IDE — Making code quality visible

[CRAP4CSharp](https://github.com/Cyril-Andre/crap4csharp) is my fork of Microsoft's C# CRAP metric tool. It combines cyclomatic complexity and test coverage and adds machine-readable JSON/SARIF output.

[CRAP IDE](https://github.com/Cyril-Andre/crapide) explores making those insights available inside development environments, beginning with VS Code/Cursor.

*Can we make code quality easier to observe and act on during everyday development?*

### Gloire et Pouvoir — A medieval throne race, reborn on mobile

[Gloire et Pouvoir](https://gloireetpouvoir.com) is an asynchronous, turn-based medieval strategy game on iOS and Android. Originally created by Cyril André (alias Kalan) in 2000 and played for over 20 years, it is now reborn on mobile and published by Lilarisz.

Up to 10 players compete for the throne on a map of medieval Scandinavia through secret simultaneous orders — finances, military, and diplomacy — with Elo rankings and animated turn chronicles. It is built on a modern mobile and cloud backend stack (**Flutter**, **.NET / ASP.NET Core**, **Azure**); the repositories are private.

*How do you bring a game that lasted twenty years onto mobile without losing the decisions that made it last?*

### Chimera Champions — Breeding, training, and tournament battling

A fantasy creature breeding, training, and tournament battling mobile game, currently in active development. It combines creature crossbreeding and collection with training and competitive arena and tournament progression.

The client is built with **Flutter** (Clean/Onion Architecture, MVVM with Riverpod) and a **.NET / ASP.NET Core** + **EF Core** backend. The repositories are private.

*How do you keep a growing game architecture clean while the product is still taking shape?*

## Engineering principles

- **Understand before implementing.** A technically correct solution to the wrong problem is still a failure.
- **Keep architecture pragmatic.** Architecture should enable change.
- **Use AI without delegating responsibility.** Human judgment remains essential.
- **Prefer evidence over assumptions.** Testing, observability, and measurable quality matter.
- **Experiment, measure, learn.** Understanding limitations matters as much as demonstrating capabilities.

## Technologies & practices

**Languages:** C#, Dart, TypeScript, SQL  
**Backend:** .NET, ASP.NET Core, REST APIs, Entity Framework  
**Cloud & infrastructure:** Azure, Docker, CI/CD, distributed systems  
**Frontend:** Flutter, React, Angular  
**AI engineering:** Local LLMs, MLX, LM Studio, OpenCode, Spec Kit, LiteLLM  
**Practices:** Software architecture, DDD, Clean Architecture, testing, technical leadership

## Writing & perspectives

I write about software architecture, engineering practices, and the evolving role of software engineers in the age of AI.

[Read more on Lilarisz](https://lilarisz.be)

---

*The tools keep changing. The responsibility to build the right software remains.*
