# Chapter 41 — Integrate Systems with MCP

Exercises from Part VI of *Forward Deployed AI Engineering* (third edition). Put your solution in this folder.

## Exercise 41.1

Build the claims MCP server on a Postgres database with 500 fake claims.
Connect it to Claude Code and to your own tool use loop from the book.
> **Hint.** Write the adapter first and test it without MCP. Then add the MCP layer.
## Exercise 41.2

Put a claim note with an injection attack into the database.
Show that your server and host do not do the injected action.
> **Hint.** The control is not a better prompt. It is a write approval and a limited write scope.
## Exercise 41.3

Port the server to the TypeScript SDK. Compare the two versions in a short note.
> **Hint.** The posting lists TypeScript as the ideal second language.