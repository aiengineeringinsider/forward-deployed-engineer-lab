# Chapter 40 — Build with the Claude API

Exercises from Part VI of *Forward Deployed AI Engineering* (third edition). Put your solution in this folder.

## Exercise 40.1

Build the extraction service from this chapter for 50 sample invoices or claim notes.
Measure the field accuracy, the retry rate, and the cost per document.
> **Hint.** Write the 50 expected outputs by hand first. They are your first evaluation set.
## Exercise 40.2

Add prompt caching to the extraction service. Measure the cache hit rate and the change in latency.
> **Hint.** The tool definition and the instructions are the stable prefix. The document is not.