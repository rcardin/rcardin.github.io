---
layout: post
title:  "🎓 Agentic Software Engineering: Two Lectures at the University of Padua"
date:   2026-12-19 09:00:00
comments: true
categories: ai agents software-engineering java
tags:
    - ai
    - agents
    - software-engineering
    - java
summary: "I prepared two lectures on agentic software engineering for the Software Engineering course of the Department of Mathematics of the University of Padua. The slides and a Java demo project are on GitHub"
social-share: true
social-title: "Agentic Software Engineering: Two Lectures at the University of Padua"
social-tags: "AI, Agents, Software Engineering, Java"
math: false
github-repo: https://github.com/rcardin/agent-eng-workshop
github-repo-title: "Slides and demo project on GitHub"
---

I prepared two lectures on agentic software engineering for the Software Engineering course of the Department of Mathematics of the University of Padua. The lectures show how agents enter the software development lifecycle. Each lecture is 90 minutes long. The examples use Claude Code and a small Java project.

All the material is in a new GitHub repository: [rcardin/agent-eng-workshop](https://github.com/rcardin/agent-eng-workshop). You can read the slides, run the demos, and use the material for your own lectures.

## The two lectures

| | Title | Slides | Demo |
|---|---|---|---|
| Lecture 1 | The Agent: Prompt, Context, Harness | [PDF](https://github.com/rcardin/agent-eng-workshop/blob/main/slides/lecture-1.pdf) | The same task, four times |
| Lecture 2 | The System: Loops, Factories, Lifecycle | [PDF](https://github.com/rcardin/agent-eng-workshop/blob/main/slides/lecture-2.pdf) | From a need to a pull request |

The first lecture is about one agent. It shows what changes when you give the agent only a prompt, then a context, then a full harness. The second lecture is about the system around the agent: how the work goes from a need to a pull request.

## The demo project

The demo is a small library loan service with a hexagonal architecture. It contains some legacy code on purpose. One script, `gate.sh`, runs all the sensors:

- Format, with Spotless
- Tests and architecture rules, with JUnit and ArchUnit
- Lint, with PMD
- CRAP score
- Mutation testing, with PIT

To run the demos, you need JDK 25 or later, Maven, and Claude Code. The second demo also needs the `gh` CLI.

{% highlight shell %}
cd demo && ./gate.sh
{% endhighlight %}

## Demo 1: the same task, four times

The agent gets the same task four times. Each time, it starts from a different state of the repository: with or without guides, and with or without sensors.

| | No sensors | Sensors |
|---|---|---|
| **No guides** | `run-1-prompt` | `run-x-sensors-only` |
| **Guides** | `run-2-context` | `run-3-harness` |

Each starting state is a branch. A script starts one isolated session for each run, and a second script applies the same sensors to each result. Thus, you can compare the four results with the same rules.

## Demo 2: from a need to a pull request

The second demo starts from a need written in plain language. A workflow of agents changes the need into issues, implements them, and opens a pull request. The results of my rehearsal are in the repository: you can read the issues and the pull request that the workflow made.

## Licenses

The code, the scripts, and the demo project have the MIT License. The slides have the CC BY 4.0 license. Thus, you can use them again in your courses and talks.

If you find the material useful, please leave a star ⭐ on the [repository](https://github.com/rcardin/agent-eng-workshop).
