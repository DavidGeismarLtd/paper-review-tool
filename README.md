# Paper review tool

A tool to help research reviewers understand, run and verify the papers they review.

> Status: early exploration. The name is a working name, and no tech stack has been chosen.

## The problem

AI checks have been flagging important mistakes in many published papers. Our starting belief is that part of the cause is that papers are hard to review in their current format:

- It is hard to tell which piece of code relates to which piece of text.
- When a paper comes with code, it is hard to run it properly and confirm the results.
- Reviewers often have to take the author's word for it. A well organised repo with a Docker setup appears to be rare.

These are assumptions to test, not established findings.

## The idea

An agent that acts as a facilitator for the reviewer. It could:

- Turn a paper into an interactive, collaborative view, similar to Google Colab or a Jupyter notebook but easier to use.
- Link each part of the text to the code behind it.
- Generate a GitHub repo with the infrastructure and Docker setup needed to run the code and check the results.

## How we plan to start

1. Find the research fields with the most reported mistakes in the last 2 to 3 years, including mistakes flagged by AI.
2. Talk to experienced reviewers in those fields about how they work and where they get stuck.
3. Build a first version with the reviewers who want to help shape it.

## Documents

- [Research findings and action plan](docs/findings.md): which fields to explore first, what already exists, the interview guide and a six-week plan.
- [Reviewers to consider for interviews](docs/reviewers.md): ten people each in epidemiology and economics, with sources, published work contacts and how to approach them.

## Open questions

- Which fields have the most mistakes, and how reliable are the AI flags?
- How much of the problem comes from the paper format, and how much from other causes such as reviewers' time or incentives?
- How do we find experienced reviewers to talk to, given that peer review is often anonymous?
- What should the first version do: the interactive view, the text to code links, or the runnable repo?
- What can the tool offer when a paper has no code or data available?
- Who would benefit from it first: reviewers, journals, conferences or authors?
