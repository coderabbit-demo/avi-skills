---
name: product-quiz
description: Quiz the user on a CodeRabbit subject - a product, or a topic such as security or billing - using real customer questions pulled from calls
---

# Product quiz

Build a short quiz from questions customers have actually asked, present each one as the customer
raising it, and grade the user's written reply.

Arguments: number of questions (default 5),  subject (optional, defaults to everything), sources
(default: every source in the lookup that is currently connected).

## 1. Resolve the subject

If given a subject, look it up in [subjects.md](subjects.md) to get its search terms per source.

Where more than one entry in subjects.md matches the given subject, ask the user to clarify. Always
do this around Security - check whether the user meant CodeRabbit Security the product, or
CodeRabbit security the aspect.

If the subject you are given is not in subjects.md, list the available subject names to the user and
ask them to try again.

If not given a subject, use the instructions under 'all'

## 2. Gather candidate questions

For each requested source that is connected, search with that subject's terms.  Skip a source that
isn't connected or that doesn't have a defined query and tell the user which were skipped.

- **Gong**: `get_session_context` for the workspace, then `research_conversations` with the
  subject's Gong query, appending "on external customer calls in the last 90 days" (or the user's
  given time window) to the query - research_conversations has no date or internal/external
  parameter. Then append "- list up to 15 distinct questions customers asked, each with the answer
  CodeRabbit gave (if any) and the call ID". A bare topic query returns a broad summary plus dozens
  of snippets (~70KB), which overflows the tool output. Set `includeSources: false` since we get the
  IDs anyway.
  The task is asynchronous and can take a few minutes; tell the user it's running while polling.
  If the result is still too large it's saved to a file - extract from it with `jq` rather than
  reading it whole.
  Snippets often cut off before the answer. Use `get_transcript` on a chosen call to get the exact
  wording of the question and the full answer given.

Keep questions a customer actually put to us. Drop small talk, internal chatter and questions about
pricing/contract unless the subject entry says otherwise. Also drop hiring interviews and other
non-customer calls, and non-English conversations - Gong returns both.

Re-use cached results of previous searches when re-invoked with the same arguments, but only when
there are enough results to avoid repeating questions.

Drop any questions that are specifically asking about support channels - slack channels, support
ticket SLAs etc. - since we have no way to score these on correctness.

## 3. Build the quiz

Pick N questions, varied in topic. For each, record:

- the customer's question, lightly rewritten so it reads standalone
- source and link (call ID / ticket ID), shown only after grading
- source type (call, email, ticket)
- the answer we gave, if the source has one - used as a grading reference
- the docs answer: use https://docs.coderabbit.ai/llms.txt to find the relevant pages and note what
  they say, or that they don't cover it. The index has two levels: some entries (e.g.
  `_llms/review.txt`) are themselves indexes, so follow them down to the actual `.md` pages.


## 4. Ask

One question at a time. Frame it as the customer speaking, in context, matching the source type:
e.g.:

> On a call, an engineering manager at a mid-size customer asks: "…question…"

> In a ticket, a developer at a startup asks ...

Don't intentionally refer to company or person names from the source but don't obsess over hiding
them.

Wait for the user's written reply.

This is a learning tool for the user; allow them to ask for hints and tips if that's how they want
to use the tool, but don't prompt them to.

## 5. Grade

Score each reply on two axes, 1-5, with one or two lines of reasoning each:

- **Correctness**: accurate, complete, no overpromising; against the docs answer recorded in step 3
- **Tone**: suited to a customer - clear, confident, not defensive, no jargon dumping, acknowledges
  the concern.

Then show what was actually said in the source, and its link.

If the docs don't cover the question, check [documentation_gaps](./documentation_gaps.md); if that
file does cover the question then use that content as if it were documentation for scoring purposes.

If the question is covered neither by the docs nor documentation_gaps then score entirely against
the answer given in the sources. Remember these undocumented questions for the summary, and the answer
from the source.

If there was also no answer given in the exchange, score them only on tone and leave the correctness
score out of totals. Tell the user this. Remember this as an undocumented question for the summary.

The user has enough time here to "check and get back to you" so this is not a good-enough answer;
if they try that, tell them this and wait for them to try again, but don't mark them down for it.

Note incorrectness around limits and caps that would be easily looked up in documentation but do
not mark down for not giving a figure; the test is of knowing there is a cap, not of memorising
the numbers.

## 6. Summarise

Pause for input after printing the last question; offer the user a summary

The summary will be made up of per-question scores, totals, and the weakest topics to revisit. Mention
questions where the user needed help.

List each question that is neither answered by the documentation nor listed in
[documentation_gaps](./documentation_gaps.md), and for which we have a (probably) correct answer from
the call/email/ticket and suggest the user ask in #documentation on slack for these to be documented.

For those where there is no known answer because they were also not answered in the source, check
the topic is not listed in [documentation_gaps.md](documentation_gaps.md)
and if not, suggest the user figure out the right answer and raise these in #documentation too. Assume
there is no more detail to add to documentation_gaps.md; any aspect not mentioned in that file is
not generic enough for it to be possible to have a general score.


<!-- TODO: persist results anywhere? (probably not at first) -->
