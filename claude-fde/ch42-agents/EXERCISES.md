# Chapter 42 — Build Agents: Claude Code, Skills, and Subagents

Exercises from Part VI of *Forward Deployed AI Engineering* (third edition). Put your solution in this folder.

## Exercise 42.1

Build the hub-and-spoke triage agent from the book. Use your MCP server from the book.
Package the triage rules as a skill and the reviewer as a subagent.
> **Hint.** Start with one tool loop. Split into workers only where the evaluation shows a context or quality problem.
## Exercise 42.2

Make the agent fail on purpose: a tool time-out, a malformed claim, and an injection in a note.
Show that the agent recovers or escalates in each case.
> **Hint.** Write each failure as a test case in your evaluation set.