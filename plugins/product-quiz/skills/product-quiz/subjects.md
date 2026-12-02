# Subject lookup

Search terms per subject, per source. Keys are what the user types.

<!-- TODO: fill in real terms. Gong queries are natural-language
     (research_conversations); Pylon shape TBD. -->

## all

- aliases:
- gong: "Customer technical questions about CodeRabbit"

## Subjects

### intro

- aliases: onboarding
- gong: Customer questions about Coderabbit from calls whose titles include the phrases 'coderabbit 100', 'coderabbit 101', 'coderabbit 102', 'coderabbit 103' or 'best practices'

### enterprise

- gong: Customer questions about Coderabbit from calls with accounts including CodeRabbit staff who have a title including the word 'Engineer' and/or 'Enterprise'

### start-up

- gong: Customer questions about Coderabbit from calls with accounts including CodeRabbit staff who have a title including the word 'Engineer' and/or 'Startup'

### data-security

- aliases: privacy, data
- gong: "Customer questions about CodeRabbit security and data privacy: whether code is stored or
  retained, whether it is used to train models, how the review sandbox is isolated, and compliance
  or certifications such as SOC 2"
- notes: Docs answers are mostly in the FAQ's data privacy section; the trust centre is
  https://trust.coderabbit.ai/

### billing

- aliases: pricing, plans
- gong: "Customer questions about how CodeRabbit billing works: plans and what each includes, seats,
  review rate limits, usage-based add-ons, trials, and what is free during betas"
- notes: Include pricing and plan questions - this overrides step 2's filter. Grade on how billing
  works, not on quoted prices or discounts, which change often; drop questions that are about
  negotiating a specific deal.

### config

- aliases: config-session
- gong: Customer questions that arose from Config Sessions and Config Working Sessions, around 
  severity thresholds, auto-approval, pre-merge-checks, seat-assignment and wider questions 
  on best-practices, workflows, team structure and shape and ways of making better-use of CodeRabbit.
- notes: specific config keys and default values are still not required; giving a specific-but-wrong
  answer is incorrect, but saying "there is a number and I don't know it" is a pass.

## Products

### security

- aliases: secure, deep-scan
- gong: Customer questions about the Coderabbit Security product: Deep Scan, Delta Scans, the
  attack surface map, runtime verification of findings, Security Blast Radius, Security
  Architecture Review, and the Security check for merge enforcement. Only include questions about
  this product, not general questions about how CodeRabbit handles customer data, and ignore calls
  where 'security' only appears in the customer's company name
- notes: Docs answers are in the "Secure" section of llms.txt (security/*.md). Deep Scan is
 usage-based and billed separately - grade on knowing that, per step 5's rule on limits.

### deployment

- aliases: self-hosted, on-prem, hosting
- gong: "Customer questions about how CodeRabbit is deployed and reaches their systems: SaaS versus
  self-hosted, self-hosted or private Git servers, firewalls and VPNs, IP allowlisting, reverse
  tunnels, and which Git platforms are supported"
- notes: Self-hosted CodeRabbit has eligibility conditions (plan and seat count) - grade on knowing
  they exist, per step 5's rule on limits.

### triage

- aliases: triage-rules
- gong: "Customer questions about CodeRabbit Triage: the cross-repository queue of open PRs ranked
  by need and value, Priority Guidance for shaping that ranking, and Triage rules that merge
  low-risk PRs, close stale ones, auto-fix CI failures and review feedback, or send Slack reminders"
- notes: Docs answers are under triage/*.md. Rules have conditions - Team plan or above, org admin
  to save merge/close/auto-fix rules, Coding Agent access for auto-fix, not available on
  self-hosted, and provider support varies (GitLab is beta). Grade on knowing these exist, per
  step 5's rule on limits.

### explain

- aliases: change-stack
- gong: "Customer questions about CodeRabbit Explain (formerly Change Stack): the review workspace
  that turns a pull request into a structured walkthrough a reviewer can read, ask questions of and
  act on"
- notes: Docs answers are under change-stack/*.md. Explain hosts the Verify tab and Security Blast
  Radius; questions mainly about those belong to the verify and security entries.

### coding-agent

- aliases: agent, autofix
- gong: "Customer questions about the CodeRabbit Coding Agent: turning requests, review findings,
  plans, failing CI, merge conflicts or security findings into cloud tasks; writing a plan first
  and steering it; delivery as a direct commit, stacked PR or proposed patch; and starting tasks
  from Jira or Linear issues"
- notes: Docs answers are under code/*.md; Automations and Fix comments are related. Agent minutes
  are billed separately - grade on knowing that, per step 5's rule on limits.

### verify

- aliases: <!-- TODO -->
- gong: "Customer questions about CodeRabbit Verify" <!-- TODO: refine -->
- pylon: <!-- TODO -->
- notes: <!-- TODO: anything out of scope for this subject's quiz -->

<!-- Copy the block above for each new subject. -->
