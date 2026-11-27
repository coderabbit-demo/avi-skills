# product-quiz

Get quizzed on the product, using real questions from customers.

## Install

See the README at the root of this repo: [/README.md](../..//README.md)

## Usage

    /product-quiz ask me five questions on billing

    /product-quiz ten questions from all products

## Products

The [products.md](./skills/product-quiz/subjects.md) file defines products and how to find them.

Currently supported products are:

* `intro`: Use calls that were presenting the 100, 101, 102 or best-practices calls. Probably mostly customers just getting into CodeRabbit
* `enterprise`: Questions from Enterprise customers; uses calls where participants have a job title including 'Enterprise'
* `start-up`: same as Enterprise, but for startups
* `security`: Security, data-privacy, isolation, compliance etc. questions
* `deployment`: Questions specifically around CodeRabbit deployments and access, includes self-hosted and saas, questions around VPNs, allowlisting, reverse tunnels, git platforms
* `billing`: This is the only one that cares about specific figures; questions on how billing works, where limits are on different tiers etc,; all other topics assume you can look up the numbers.

## What to expect

Here's one question from a prompt `/product-quiz ten inro questions`:

![](assets/question.png)

It's worth giving an answer in the customer-facing language you'd use, since you get scored on tone as well. At the end of the session there's a summary with your scores per-question, topics to revisit, and a list of things we've discovered to not-be-documented.

![](assets/summary.png)

## Sources

This was intended to draw heavily from Pylon and secondarily from the rather fewer Gong calls, but
Pylon access is less-widespread so currently it's Gong-only.

It uses Gong's MCP to find calls, see subjects.md for how it gets from a subject declaration to a
query.
