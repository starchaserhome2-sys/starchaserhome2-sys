# Ntshembho Mhlongo

**AI Engineer · Polokwane, South Africa**

AI-assisted software development · Agentic developer tooling · Software evaluation

A test report says the repair passed. **Which revision did it examine?**

I’m an early-career AI engineer with a background in software engineering and data science. I design tools for people who need to decide which work to delegate to an AI assistant and whether to trust the software it returns.

[Explore my engineering website](https://ntshembho-mhlongo.stunningcalf2.chatgpt.site/) · [Read the research](https://github.com/starchaserhome2-sys/ai-engineering-research) · [Inspect the developer tools](https://github.com/starchaserhome2-sys/anti-tsv-workflows)

## How I review a change

![Check function, constraints, architecture, test quality and evidence for the same revision. Reject on failure, withhold on unresolved evidence and accept only with five passes.](decision.svg)

In a Benchline calibration session, NVIDIA Nemotron Ultra passed two checks on the starting files. At request six it edited the queue selector. Four later checks were unavailable. I kept the draft in the record and left its correctness open.

[Try the five-gate exercise](https://ntshembho-mhlongo.stunningcalf2.chatgpt.site/#lab-gates) · [See the edit](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/sessions/orchestration-ultra-l3-01-f.md#request-6) · [Inspect the decision logic](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/implementation/relay/field/judge.py#L66) · [Read the tests](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/implementation/relay/tests/test_judge.py)

## From a spreadsheet to developer tools

I wanted to build a quantitative trading system. I started in Excel, then turned to Python when I needed the analysis to keep up with new observations. As my private project, MLQAHFTSS, grew, I kept losing the reasoning behind changes between AI sessions. I began modelling what a developer should hand to a tester and which decisions a reviewer could make.

- **Learning and review.** [Simulate Learning](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/main/research/simulate-learning.md) explores how people might practise professional decisions with AI. I tested a narrower question about AI reviewers. Across [ten paired incidents](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/chapters/12.md), the reviewers scored 10/10 both with and without a written lesson. The baseline left no room to measure a gain.
- **Agent architecture.** In [The Six Vessel](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/guides/six-vessel.md) I drew on established research to design how an agent can use feedback to retry, replan or escalate a failed change. I prototyped selected mechanisms with AI assistance. In [Hermes–OMAS](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/chapters/06.md) I limited delegation to four of 45 configured profiles. A reviewer could flag a fault without assigning the repair.
- **Working software.** [Anti-TSV](https://github.com/starchaserhome2-sys/anti-tsv-workflows) implements part of my [agentic development method](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/guides/lifecycle.md). Five simulated roles use Python tools and a SQLite journal to tie a review to the exact code tested. In a [catalogue exercise](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/main/employer_lab/SAMPLE_RUN.md), search found an existing lamp. A separate rejection test exposed a missing new product. Inspect the [underlying configuration defect](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/main/anti_tsv/fixtures/config_parity/UPSTREAM.md), [review logic](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/main/anti_tsv/change.py) and [tests](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/main/tests/test_change.py).
- **AI evaluation.** I designed [Benchline](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/guides/conditions.md) around twelve assignments and six environments. In six Lightning sessions, [42 of 57 requests](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/chapters/07.md) went to reading individual files. I directed a change to support grouped reads. Eight later calibration attempts produced two draft edits. Neither was submitted or independently verified. The effect on repair quality remains unknown.

## How I work

I set the requirements, choose the architecture and decide what evidence warrants acceptance. AI assistants contributed substantially to research, design, coding, testing, debugging and writing. The specialist roles are simulations within my independent work.

My long-term engineering interests centre on intelligent developer tools, agentic software development and evaluation systems that help engineers determine when to trust a change and when to investigate further.
