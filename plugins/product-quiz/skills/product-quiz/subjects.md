# Subject lookup

Search terms per subject, per source. Keys are what the user types.

<!-- TODO: fill in real terms. Gong queries are natural-language
     (research_conversations); Pylon shape TBD. -->

## all

- aliases:
- gong: "Customer technical questions about CodeRabbit"

## intro

- aliases: onboarding
- gong: Customer questions about Coderabbit from calls whose titles include the phrases 'coderabbit 100', 'coderabbit 101', 'coderabbit 102', 'coderabbit 103' or 'best practices'

## enterprise

- gong: Customer questions about Coderabbit from calls with accounts including CodeRabbit staff who have a title including the word 'Engineer' and/or 'Enterprise'

## start-up

- gong: Customer questions about Coderabbit from calls with accounts including CodeRabbit staff who have a title including the word 'Engineer' and/or 'Startup'

## security

- aliases: privacy, data
- gong: "Customer questions about CodeRabbit security and data privacy: whether code is stored or
  retained, whether it is used to train models, how the review sandbox is isolated, and compliance
  or certifications such as SOC 2"
- notes: Docs answers are mostly in the FAQ's data privacy section; the trust centre is
  https://trust.coderabbit.ai/

## deployment

- aliases: self-hosted, on-prem, hosting
- gong: "Customer questions about how CodeRabbit is deployed and reaches their systems: SaaS versus
  self-hosted, self-hosted or private Git servers, firewalls and VPNs, IP allowlisting, reverse
  tunnels, and which Git platforms are supported"
- notes: Self-hosted CodeRabbit has eligibility conditions (plan and seat count) - grade on knowing
  they exist, per step 5's rule on limits.

## billing

- aliases: pricing, plans
- gong: "Customer questions about how CodeRabbit billing works: plans and what each includes, seats,
  review rate limits, usage-based add-ons, trials, and what is free during betas"
- notes: Include pricing and plan questions - this overrides step 2's filter. Grade on how billing
  works, not on quoted prices or discounts, which change often; drop questions that are about
  negotiating a specific deal.

## verify

- aliases: <!-- TODO -->
- gong: "Customer questions about CodeRabbit Verify" <!-- TODO: refine -->
- pylon: <!-- TODO -->
- notes: <!-- TODO: anything out of scope for this subject's quiz -->

<!-- Copy the block above for each new subject. -->
