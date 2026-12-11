---
date: '2026-12-11T10:12:38+01:00'
title: 'Agentic Code vs My Code'
description: 'Comparing handcrafted code with AI agent-generated code — weighing speed and extra features against simplicity, readability, and intentional code.'
tags: ["AI", "Software Development"]
---

<<<<<<< HEAD
## Xmas Tree
=======
## Xmas tree
>>>>>>> abb5f98ef03a8f36c3b2369e2e05f96a9aea6e39

I bought some [Xmas trees for Raspberry Pi](https://thepihut.com/products/3d-rgb-xmas-tree-for-raspberry-pi) a few years ago, and I unpack and configure them before every Christmas. In previous years, I wrote the software for the tree myself, but this year I let an AI agent do it.

![Two Raspberry Pi Christmas tree LED boards lit up on a wooden shelf](/images/raspberry-pi-christmas-trees.jpg)


## Code differences

There were significant differences in the resulting code, similar to what I observed when I first asked an agent to optimize a PowerShell script:

<blockquote class="twitter-tweet"><p lang="en" dir="ltr">But the resulting code is 6x more lines of code. Objectively better by many metrics, but it lacks the clarity of the old code.</p>&mdash; Arve Svendsen (@arvesv) <a href="https://x.com/arvesv/status/1973005881957851598?ref_src=twsrc%5Etfw">September 30, 2025</a></blockquote>
<script async src="https://platform.x.com/widgets.js" charset="utf-8"></script>

## My Code

- Much smaller size (roughly a fifth of the agent-generated code or less)
- Contains only the minimal code needed to complete the task
- Lacks documentation
- Easier to understand (in my opinion)

## The Agentic Code

- Follows best practices, including test code and documentation, but spreads functionality across multiple files
- Includes extra features (such as a web dashboard)
- Harder to read and navigate in the code

---

The agent produced results much faster, and the end product offered a smoother experience for the end user. An AI agent is a required tool in a developer's toolkit.

The agent optimized for completeness, while I optimized for simplicity and readability.

## Intentional Code

I believe my handcrafted code is better suited for a developer who needs to read and maintain it. I strive to write concise, transparent code that avoids bloat. AI summarized the *Intentional Code*[^1] philosophy as follows:

> Writing software with deliberate purpose and clear trade-offs—focusing on why code exists and how readers understand it, rather than blindly following rigid design rules.


I want code to reflect that mindset. 

## How to get an agent to write Intentional Code?

Agents can write code. But I want the code to be simple and readable. How can I tell the agent to only follow best practices when
it does not add to the complexity. Perhaps by creating a rule that says: Don't blindly follow rules 🙂

[^1]: See [intentionalcode.com](https://intentionalcode.com/) and [David Whitney on
Intentional Code](https://www.youtube.com/watch?v=8j4fhsLcT4k&t=1427s).
