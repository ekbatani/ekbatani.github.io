---
title: "From Microservices to AI Agents: What Distributed Systems Still Teach Us"
description: AI agents bring new capabilities, but reliable workflows still depend on clear boundaries, safe retries, and visible decisions.
date: 2026-12-26
tags: [ai, agents, architecture, distributed-systems]
draft: false
linkedin: false
---

An AI agent can look like a new kind of software component: give it a goal, a few tools, and let it decide what to do. But once several agents need to work together, familiar problems return. They need clear responsibilities, reliable communication, limits on what they can access, and a way to recover when something goes wrong.

The model may be new. Many of the engineering questions are not.

## Give each agent a clear job

A microservice is easier to understand when it has a defined responsibility. An agent benefits from the same clarity.

An agent that can research, write code, deploy it, manage billing, and answer customers may sound convenient. It is also difficult to reason about. When something goes wrong, it can be hard to tell which decision led there and what else the agent might have touched.

I prefer starting with a narrower question: what decision or piece of work does this agent own? Then give it the context and tools needed for that job.

That boundary should exist in permissions, too. Instructions can say “only work on this project,” but access controls are what make that limit real.

## Treat communication as unreliable

Distributed systems deal with delayed messages, timeouts, retries, and partial failures. Agent workflows face the same problems, plus another: an agent can return an answer that looks complete but misses the point.

Suppose one agent asks another to review a proposed change. A useful response needs more than “looks good.” It should identify the change it reviewed, the checks it performed, and any uncertainty that remains. If the proposal changes, the review may no longer apply.

The same principle applies to human approval. An approval should be tied to a specific action and version. A revised deployment plan deserves a fresh decision.

## Design for retries

A service may receive the same request twice. An agent may retry a tool call because it did not receive a response. If that action sends a message, creates a record, or places an order, repeating it can matter.

Where possible, make operations safe to repeat. Give consequential requests a unique identifier, record their status, and check whether the action has already happened before trying again.

When the result is uncertain, stopping to check is often better than retrying blindly. “I do not know whether this succeeded” is a useful system state.

## Make decisions visible

Logs in a distributed system help explain what happened across services. Agent workflows need a similar trail, but the useful details are slightly different:

- What task was the agent given?
- Which sources and tools did it use?
- What action did it propose or take?
- Where was a human decision required?
- What failed or remained uncertain?

This does not mean saving every internal detail. It means keeping enough evidence for someone to understand and review the outcome, while protecting secrets and sensitive data.

A confident final answer is not a substitute for an auditable process.

## Keep critical rules outside the model

An agent can help interpret information and propose a next step. Critical boundaries should not depend only on whether it follows an instruction.

For example, an approval gate can prevent a deployment until a person accepts a specific change. Access controls can restrict an agent to one repository. A validation layer can reject an unsafe database query before it runs.

These rules may feel less exciting than adding another agent. They are also what make it possible to use agents with more confidence.

## Start with one useful workflow

Not every problem needs a team of agents. A single agent with a clear task, limited tools, and a review step may be easier to build and maintain.

Add another agent when it solves a concrete problem: a separate responsibility, a distinct set of permissions, or a review that benefits from an independent pass. Otherwise, each extra handoff adds latency, cost, and another place for context to be lost.

I think the opportunity is not to reproduce an organization chart in software. It is to combine flexible reasoning with the habits that make dependable systems work: clear boundaries, explicit state, observable decisions, and careful handling of failure.

Start there, and the agents become easier to trust because the system around them earns that trust.
