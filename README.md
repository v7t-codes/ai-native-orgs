# AI-Native Orgs

A curated reading list on how engineering organizations work once agents write most of the code. Every entry is first-hand, written by the engineers, researchers and leaders who did the work, and carries specifics a peer can act on: numbers, code, architecture, named tools or postmortems.

The list began as background reading for an Accel Founder Connect roundtable on AI-native engineering. Last updated November 2026.

**Contents:** [Reading path](#reading-path) · [Topics](#topics) · [Organizations](#organizations) · [People](#people) · [Inclusion bar](#inclusion-bar) · [Contributing](#contributing)

## How the repo is organized

| Folder | One file per | Best for |
|---|---|---|
| [`topics/`](topics/) | practice area | a specific problem, with what worked elsewhere |
| [`orgs/`](orgs/) | company or lab | everything one organization has published |
| [`people/`](people/) | practitioner | one author's work across companies |

A piece appears in every file it belongs to. An Anthropic post on harnesses is listed in `orgs/anthropic.md`, in its author's file and in `topics/harnesses.md`. 🟢 marks a must-read, at most three per file. Entries tagged `borderline` are vendor benchmarks or launch posts kept for a stated reason.

## Reading path

The AI-native software lifecycle in eleven steps, one or two pieces each, in reading order. Refreshed November 2026.

1. **The shift.** OpenAI, [Harness engineering](https://openai.com/index/harness-engineering/) (1M lines, 0% hand-written, five months), and Anthropic, [Effective harnesses for long-running agents](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents). Topic: [harnesses](topics/harnesses.md).
2. **An org-wide rollout.** Intercom (Fin), [2x, nine months later](https://ideas.fin.ai/p/2x-nine-months-later): one target for all of R&D (merged PRs per head), 93.6% of PRs agent-driven, and the side effects it measured. Topic: [rollout & adoption](topics/adoption-rollout.md).
3. **Context before code.** Anthropic, [The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory) (a maintained wiki plus search scored 61% against 53% for search alone), and Meta, [Mapping tribal knowledge](https://engineering.fb.com/2026/04/06/developer-tools/how-meta-used-ai-to-map-tribal-knowledge-in-large-scale-data-pipelines/). Topic: [memory, context files & skills](topics/memory-and-context.md).
4. **Skills, rules and hooks.** Anthropic, [How we use skills](https://claude.dev/blog/lessons-from-building-claude-code-how-we-use-skills/), and Vercel, [AGENTS.md outperforms skills](https://vercel.com/blog/agents-md-outperforms-skills-in-our-agent-evals) (the skill was never invoked in 56% of runs). Topic: [memory, context files & skills](topics/memory-and-context.md).
5. **Plans and specs.** Asana, [Spec-driven development after three months](https://asana.com/inside-asana/spec-driven-development), and AWS, [AI-DLC workflows](https://github.com/awslabs/aidlc-workflows). Topic: [AI-DLC & spec-driven development](topics/aidlc-and-spec-driven.md).
6. **Verification and review.** Anthropic, [How the Claude Code team does code review](https://claude.dev/blog/solving-code-review-at-anthropic/) (merged PRs more than doubled while the reverted share fell by more than 40%), and [How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/). Topic: [code review](topics/code-review.md).
7. **Rewriting legacy code.** Bun, [Rewriting Bun in Rust](https://bun.com/blog/bun-in-rust), and GitHub, [Migrating the Copilot runtime to Rust](https://github.blog/ai-and-ml/generative-ai/migrating-the-github-copilot-runtime-to-rust-using-copilot/). In both, the old code's tests decide what counts as done. Topic: [legacy modernization](topics/legacy-modernization.md).
8. **Running it as a factory, and the cost.** Uber, [Running a software factory efficiently](https://www.uber.com/us/en/blog/efficient-software-factory/) (70%+ of PRs from agents, total AI spend roughly flat since April), and Airbnb, [Cost per task](https://aws.amazon.com/blogs/machine-learning/how-airbnb-uses-cost-per-task-to-operate-coding-agents-on-amazon-bedrock/). Topic: [SDLC & coding loops](topics/sdlc-coding.md).
9. **Measuring what ships.** Chen & Stratton, [Bottlenecks in software production](https://fion.ac/jellyfish.pdf) (655 firms: PRs up 36% after agent adoption, submission-to-merge time up 56%), and Demirer et al., [Writing code vs. shipping code](https://www.mertdemirer.com/Papers/Demirer_Writing_vs_shipping_code.pdf). Topic: [metrics](topics/metrics.md).
10. **Security.** Anthropic, [Project Glasswing: an initial update](https://www.anthropic.com/news/glasswing-initial-update); Cloudflare, [What Mythos showed us](https://blog.cloudflare.com/cyber-frontier-models/); and the critical [VulnCheck November review](https://www.vulncheck.com/blog/anthropic-glasswing-november-update). Topic: [security](topics/security.md).
11. **Infrastructure at agent scale.** Anthropic, [Redesigning source control](https://www.anthropic.com/engineering/redesigning-source-control) (2,500 to 30,000+ merges a day between May and September), and OpenAI, [Scaling Git](https://openai.com/index/scaling-git-at-openai/). Topic: [version control](topics/version-control.md).

## Topics

Ordered roughly as the reading path runs, from the coding loop out to the organization and the product.

| Topic | Covers |
|---|---|
| [Foundational reading](topics/foundational.md) | The pieces that frame the field, and field-wide evidence on what agents do to commits, review time and shipped work |
| [SDLC & coding loops](topics/sdlc-coding.md) | The inner loop after it moved to background and cloud agents; software factories and cost per task |
| [AI-DLC & spec-driven development](topics/aidlc-and-spec-driven.md) | Written plans, clarifying questions and approval gates before agent work: AWS AI-DLC, BMAD, Asana |
| [Code review & PR workflow](topics/code-review.md) | Review as the main constraint: which changes need a human, small PRs, separate AI reviewers |
| [Legacy modernization](topics/legacy-modernization.md) | Rewrites and fleet-wide upgrades where the old code's tests are the referee |
| [Version control at agent scale](topics/version-control.md) | What agent merge volume did to git, and the rebuilds at Anthropic, OpenAI, GitHub and Cursor |
| [Internal tooling & agent harnesses](topics/harnesses.md) | Harness vocabulary (guides, sensors, planner, generator, evaluator), what a harness costs, and what to delete as models improve |
| [Memory, context files & skills](topics/memory-and-context.md) | Memory layers, AGENTS.md and CLAUDE.md, skills, and the org knowledge bases agents read |
| [Evals & QA](topics/evals-qa.md) | Error analysis and LLM judges (Hamel Husain, Eugene Yan), and coding-agent evals built from a team's own merged PRs |
| [Reliability & failure modes](topics/reliability.md) | Hallucinations, fallbacks and observability, and what agent volume does to production |
| [Security](topics/security.md) | Models finding vulnerabilities at volume (Project Glasswing), and securing the agents themselves |
| [Metrics that hold up](topics/metrics.md) | What to measure when PR and commit counts rise faster than shipped work |
| [Rollout & adoption](topics/adoption-rollout.md) | First-person accounts of taking agents org-wide, with numbers |
| [Org, hiring & culture](topics/org-and-hiring.md) | Changing roles, the junior share of hiring, and interviews rebuilt for AI |
| [Org-wide personal agents](topics/orgwide-personal-agents.md) | One shared company agent for every employee: Shopify's River, Stripe's Kai, Sierra's Pinecone |
| [Org-wide data layer](topics/orgwide-data-layer.md) | Making company facts agent-ready: maintained knowledge files and graphs, one gateway to company systems |
| [AI-native products](topics/ai-native-products.md) | AI in the product's critical path, including application companies that post-train their own models (Harvey, Decagon) |

## Organizations

| Organization | Known for |
|---|---|
| [Anthropic](orgs/anthropic.md) | Claude Code and the harness vocabulary; merges grew from about 2,500 to 30,000+ a day (May to September 2026) and the monorepo moved off git |
| [Augment Code](orgs/augment-code.md) | A seven-agent software factory (median time to merge 11.2h to 3.1h); its CLI rebuilt on Pi |
| [AWS](orgs/aws.md) | AI-DLC, an open development lifecycle with 5 phases, 33 stages and human approval gates |
| [Block](orgs/block.md) | A Stage 1 to Stage 6 maturity ladder and 95% adoption across engineering |
| [Cognition](orgs/cognition.md) | Devin; multi-agent design from production use, including where its earlier advice changed |
| [Coinbase](orgs/coinbase.md) | An agent for every employee, Mux for running agents in parallel, and a rebuilt hiring loop |
| [Cursor](orgs/cursor.md) | Cloud agents went from about 1 in 10 monorepo PRs (December 2025) to more than half (July 2026) |
| [Decagon](orgs/decagon.md) | Small models it trains itself, one per job, now serving over 80% of its model traffic |
| [Dropbox](orgs/dropbox.md) | Coding agents on its November 2026 redesign, and an agent that checks PRs against security design reviews |
| [Duolingo](orgs/duolingo.md) | One platform for internal agents; setting one up fell from weeks to about 10 minutes |
| [Effective AI](orgs/effective-ai.md) | A compiler for insurance rating rules that agents write against (0% error on a 43-step rater) |
| [Figma](orgs/figma.md) | Security agents with published precision: PR review went from 15% valid findings to 80% precision |
| [GitHub](orgs/github.md) | The platform view of agent traffic (40%+ of PRs start from an agent draft); the Copilot runtime ported to Rust |
| [Google](orgs/google.md) | Security agents in the SDLC; BigSleep found 45 V8 vulnerabilities against 37 for the Fuzzilli fuzzer |
| [Harvey](orgs/harvey.md) | Post-training open-weight models for long legal tasks, with graders and harnesses published |
| [Intercom (Fin)](orgs/intercom.md) | One 2x target for all of R&D, hit in nine months; 93.6% of PRs agent-driven |
| [Meta](orgs/meta.md) | Forum built to Facebook Groups parity in eight weeks; knowledge layers agents read; tests generated per diff |
| [Microsoft](orgs/microsoft.md) | A causal study of its CLI-agent rollout (24% more merged PRs); ten months of agent PR data in dotnet/runtime |
| [OpenAI](orgs/openai.md) | Codex and harness engineering; a git backend (Pando) rebuilt in 10 weeks |
| [Pinterest](orgs/pinterest.md) | Tests of whether coding agents load a skill at all (73% for Codex, 62% for Claude at baseline) |
| [PostHog](orgs/posthog.md) | Monthly PRs from 1,441 to 4,725 with reverts at 0.2%; the skill files behind its review setup |
| [Ramp](orgs/ramp.md) | Inspect (76.5% of PRs merged over six months), Glass and its Dojo skills marketplace, Latent Briefing research |
| [Razorpay](orgs/razorpay.md) | Slash, one internal agent across Slack, tickets and CI (about 100 to 1,000 PRs a week in a month) |
| [Replit](orgs/replit.md) | A/B tests on agent changes; its harness scored 72% at $2.11 per task |
| [Rippling](orgs/rippling.md) | One employee data layer underneath its AI |
| [Shopify](orgs/shopify.md) | Tobi Lütke's AI-as-baseline memo; River, an internal agent that coauthors one in eight merged PRs |
| [Sierra](orgs/sierra.md) | Pinecone, one internal agent that opened 70% of the company's PRs in a month |
| [Sourcegraph](orgs/sourcegraph.md) | Cody and agent-oriented code navigation; Amp, the coding agent that spun out of it |
| [Spawn](orgs/spawn.md) | A ten-person games company run by agents, with token spend at about 30x payroll (founder's figures) |
| [Spotify](orgs/spotify.md) | Honk and Fleet Management (2.5M+ maintenance PRs), and what happened to quality when change volume doubled |
| [Stripe](orgs/stripe.md) | Minions (1,300+ end-to-end PRs a week) and Kai, an org-wide knowledge agent |
| [Thinking Machines](orgs/thinking-machines.md) | On-policy distillation, LoRA and deterministic inference, used as post-training recipes |
| [Uber](orgs/uber.md) | 70%+ of PRs from agents with total AI spend roughly flat since April 2026 |
| [Vercel](orgs/vercel.md) | Evals of AGENTS.md against skills (100% against 79%); agent triage on Next.js |

## People

| Person | Role | Writes about |
|---|---|---|
| [Addy Osmani](people/addy-osmani.md) | Claude Code team, Anthropic | How the Claude Code team reviews and verifies agent-written code |
| [Andrej Karpathy](people/karpathy.md) | Founding member of OpenAI, ex-Tesla AI | Agent coding in practice, nanochat, autoresearch |
| [Birgitta Böckeler](people/birgitta-bockeler.md) | Distinguished Engineer, Thoughtworks | Small experiments with coding agents on real codebases |
| [Boris Cherny](people/boris-cherny.md) | Anthropic, created Claude Code | A vanilla Claude Code setup |
| [Brian Scanlan](people/brian-scanlan.md) | Senior Principal Engineer, Intercom | Claude Code across R&D: skills, hooks, plugins, telemetry |
| [Charity Majors](people/charity-majors.md) | CTO, Honeycomb | Observability and on-call |
| [Dan Luu](people/dan-luu.md) | Independent | Data-heavy essays on engineering practice, now on agentic coding |
| [Darragh Curran](people/darragh-curran.md) | CTO, Intercom | Running all of R&D on one productivity target |
| [Dex Horthy](people/dex-horthy.md) | Factory; founder of HumanLayer | 12-Factor Agents; human review of small vertical slices |
| [Eugene Yan](people/eugene-yan.md) | Applied scientist, ex-Amazon | Evals, LLM judges and ML systems |
| [Gergely Orosz](people/gergely-orosz.md) | *The Pragmatic Engineer* | What changes for engineers and managers when AI writes most of the code |
| [Hamel Husain](people/hamel-husain.md) | Independent ML engineer | Evals for AI products, starting from error analysis |
| [Lance Martin](people/lance-martin.md) | Anthropic | Context engineering and agent memory |
| [Lilian Weng](people/lilian-weng.md) | OpenAI; co-founded Thinking Machines | Lil'Log reviews of agents, reasoning, reward hacking and self-improving harnesses |
| [Lorin Hochstein](people/lorin-hochstein.md) | Resilience engineer, Airbnb | A critical view of AI for SRE and incident management |
| [Mario Zechner](people/mario-zechner.md) | Earendil | Pi, a minimal open-source coding agent |
| [Niko Grupen](people/niko-grupen.md) | ML engineer, Harvey | Post-training open-weight models for legal agents |
| [Ryan Lopopolo](people/ryan-lopopolo.md) | OpenAI | Harness engineering: a product built with no human-written code |
| [Simon Willison](people/simon-willison.md) | Co-creator of Django | Agentic engineering patterns |
| [Stephen Toub](people/stephen-toub.md) | Distinguished Engineer, Microsoft (.NET) | Coding agents in large production codebases, with data |
| [Thariq Shihipar](people/thariq-shihipar.md) | OpenAI; formerly Claude Code at Anthropic | Skills, context and task-specific harnesses |
| [Thorsten Ball](people/thorsten-ball.md) | Amp | Building agents and day-to-day agent practice |
| [Walden Yan](people/walden-yan.md) | Co-founder, Cognition | Multi-agent design from production use |
| [Will Larson](people/will-larson.md) | CTO, Imprint | Building internal agents in public; Imprint's deploy, review and PR numbers |

## Inclusion bar

An entry is written by someone doing the work and carries at least one specific: numbers, code, architecture, named tools or a postmortem.

| Included | Excluded |
|---|---|
| Engineering posts by working engineers | Vendor announcements presented as case studies |
| Talks and podcasts with hands-on speakers | Keynote summaries without technical detail |
| READMEs of internal tools in use | "Ways AI will transform engineering" listicles |
| X threads that carry their substance in the thread | Partnership press releases |
| Postmortems and accounts of what failed | Pitch decks written up as posts |

## Contributing

[CONTRIBUTING.md](CONTRIBUTING.md) has the entry format, the must-read rule and the PR rules. To flag an entry below the bar, open an issue with the `corpo` label.

## License

[CC-BY 4.0](LICENSE). Free to share and adapt with credit.

## Maintainers

Started by [Vishwajit Sasi](https://x.com/s_v7t) (AI Resident, Accel India). Co-maintainers are welcome: open an issue to help curate a section.
