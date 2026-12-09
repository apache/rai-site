Title: Apache LLMAO: metered access to LLMs for ASF projects
Date: 2026-12-09
Byline: Greg Stein
Topics: llmao, infrastructure, community
Summary: Why the ASF built llm.apache.org, a metered gateway that gives every committer Foundation-backed access to LLM inference, and the requirements and build-or-borrow choices that shaped it.
license: https://www.apache.org/licenses/LICENSE-2.0

## Where LLMAO came from

It's no secret that the ASF was [among the earliest open source foundations with a policy on generative AI-assisted contributions](https://redmonk.com/kholterhoff/2026/02/26/generative-ai-policy-landscape-in-open-source/) to our codebases. It has been in our thinking for a long while.

Sometime in the Spring of 2026 it stopped being a question of whether coding assistants belonged in an open source workflow. Committers were already using them. Pull requests arrived with a Claude Code or Codex session behind them. People were running Pi against a local model to draft tests. The toothpaste was out of the tube ... nobody was getting it back in.

What nagged at me was a much more boring question, the kind that Foundations exist to answer: who pays for the tokens?

The ASF's mission is to produce software for the public good, at no cost to those using it. We've been singularly successful at that for 25+ years, and we got there by making sure participation never depended on what was in your wallet. If inference is now a routine input to making software, the way compilers and CI minutes are, then that principle has a new line item.

The Foundation has roughly 200 project communities and about 10,000 committers (yes, really). A committer in a country where a $200/month subscription is a week's wages shouldn't be at a disadvantage against one who can expense it. A PMC shouldn't have to pass a hat around for API credits.

So the question I kept putting into email threads and Slack channels was: given that inference tokens are now part of making software, how does the Foundation provide them to its communities and committers?

LLMAO is the answer we built. The name is just the address, llm.apache.org, run together. This post is about how we got there, not how to use it. (the how-to lives at [llm.apache.org/help](https://llm.apache.org/help))

## What the question actually demands

Say it out loud, and the question unpacks into a handful of requirements. None of them are negotiable for us.

It has to use Apache identity. Every committer already has an ASF account, LDAP groups, and project memberships that the Foundation governs. Anything we built had to sign people in with that, not issue a second set of logins. OAuth against the ASF identity service was the only acceptable front door.

Usage has to be attributed. Not for surveillance, but because the Foundation is spending money, or donated credits, or rented GPU hours, on behalf of projects. The Board and the Treasurer need to know what went where. A PMC needs to know whether its allowance is going to the project's work. So every request carries a key that says who and which project, and spend is recorded against it.

It has to be limited, from day one. The Tragedy of the Commons isn't a metaphor here. It is what happens to any shared resource the week after it goes live without limits. A token allowance per project and rate limits per key were an early goal, not a hardening step we promised ourselves for later.

It has to speak the dialect the tools already speak. The coding assistants talk OpenAI-compatible HTTP, and increasingly Anthropic's Messages API. If we made committers install a special client, we'd have failed before we started.

It can't be tied to one model or one vendor. The thing committers point their tools at has to stay put while what sits behind it changes.

## Donated tokens are not a plan

That last requirement had a corollary we recognized very early. Sponsors were generous with donated credits (and we are grateful), but you can't build a service for 10,000 people on a gift that can end at a quarter's notice. Donated tokens would be welcome as overflow, and as a way to offer frontier models ... they couldn't be what the service stood on.

There was a second reason, and it mattered just as much. A great deal of what happens at Apache is private by design: PMC lists, security reports, the Board's own discussions. Committers were going to ask models about that material whether we liked it or not, and we didn't want it shipped off to a commercial provider's servers. Keeping inference on machines we rent and control was the only way to say, honestly, that a question about an embargoed vulnerability stays inside the Foundation.

So we went to the Board for a budget to self-host open-weight models on rented GPUs. That decision shaped everything after it. The system had to know about machines, not just API keys: renting them, telling a fresh one what model to run, noticing when it came up or fell over, and keeping the roster of what was serving in step with what the router believed. Capacity planning became a real question with a dollar sign on it, and we needed data to answer it.

It also meant we got to choose what to serve. Open-weight models differ a lot in what they're good at, and a project writing Rust has different needs from one answering mailing-list questions. So the catalog offers a range, people and communities pick, and we're building the tooling to see how each model actually performs on our traffic and recommend one.

We can put a new open-weight model in front of committers in about the time it takes to rent a GPU. A recipe goes into the catalog, a machine is rented, and when the model is serving, it appears for anyone with a key. When a model turns out to be a dud, it goes away just as fast. New releases become experiments rather than procurements. No amount of donated commercial access would've given us that.

## Build or borrow

Borrow. The ASF is a software foundation, and the temptation to build all of this ourselves was real. It would've been a mistake. Our tooling team is small, and every hour spent reinventing a key store or a rate limiter is an hour not spent on the parts that are actually specific to Apache.

So the decision rule was simple: use free and open source software wherever it already does the job, and write only the Apache-shaped piece ourselves.

That led to [LiteLLM](https://github.com/BerriAI/litellm). It's open source, it fronts dozens of model providers behind one OpenAI-compatible API, and in what it calls "proxy mode" it does the things we needed: keys, teams with allowances, rate limits, spend logging, routing, and hooks for our own logic.

LiteLLM calls that a proxy. I've never liked the word for this. To the person using it, it is simply the place you send your requests. I think of it as a router: the request comes in with a key, and it decides where it goes, and whether it should go at all.

LiteLLM keeps its state in Postgres, so Postgres it was. We didn't want to be clever about databases either.

That left the piece nobody was going to write for us: the thing that knows what an Apache project is, what a committer is, which PMC someone sits on, and how any of that maps onto LiteLLM's notion of teams and keys. We call that the "portal", and internally we talk about it as the "seam". It's where the Foundation's view of the world meets the router's, and where users and admins get pages that make sense to them instead of raw LiteLLM administration.

The portal signs you in with your ASF account, knows your projects from LDAP, lets you mint and revoke keys, and shows which models are available and how they're hosted. Admins get a view of the machines, the allowances, and the capacity. It never carries a prompt. Your tool talks to the router; the portal only arranges things so that it works.

![The LLMAO portal at llm.apache.org](../images/llmao-portal.png)

## Why it matters

The thing I care about most isn't the software. It's that a committer on any Apache project can sign in once, get a key, point their editor at it, and have the Foundation stand behind the inference ... the same way the Foundation stands behind their repository and their mailing list. Nobody should have to ask permission, or pull out a credit card, to participate fully in the way software is now made.

That's the mission, applied to a new kind of cost. LLMAO is just the first answer. ... and not only for Apache. A few other open source foundations have already asked about running it for their communities, and we're talking. Join us!

LLMAO is available to all ASF committers. Get started at [llm.apache.org](https://llm.apache.org/).
