# Ntshembho Mhlongo

**AI Engineer · Polokwane, South Africa**  
AI-assisted software development · Agentic developer tooling · AI evaluation · Software verification

A test report says the repair passed. **Which revision did it examine?**

I design tools and engineering environments that help people delegate work to AI and check what comes back. I started with spreadsheets and a quantitative systems project, MLQAHFTSS. As that private project grew, carrying decisions from one engineering session to the next became a research problem in its own right.

[Personal Engineering Website](https://ntshembho-mhlongo.stunningcalf2.chatgpt.site/) · [Independent research repository](https://github.com/starchaserhome2-sys/ai-engineering-research) · [Anti-TSV developer tools](https://github.com/starchaserhome2-sys/anti-tsv-workflows)

## How I review a change

![Check function, constraints, architecture, test quality and evidence for the same revision. Reject on failure, withhold on unresolved evidence and accept only with five passes.](decision.svg)

In a Benchline calibration session, NVIDIA Nemotron Ultra passed public checks twice on the starting files, then changed the queue selector. Four checks of the draft were unavailable. I can show an edit. Its correctness remains unknown.

[Try the five-gate exercise](https://ntshembho-mhlongo.stunningcalf2.chatgpt.site/#lab-gates) · [Read the case](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/sessions/orchestration-ultra-l3-01-f.md) · [Inspect the gate logic](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/implementation/relay/field/judge.py#L66) · [Read the tests](https://github.com/starchaserhome2-sys/ai-engineering-research/blob/main/implementation/relay/tests/test_judge.py)

## Work you can inspect

- **[Anti-TSV](https://github.com/starchaserhome2-sys/anti-tsv-workflows)** brings selected coordination and review mechanisms into existing developer tools. A configuration change can appear successful even when an observer rejects it late. Trace the [original defect](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/bac5dc837974fdd71a7b8d71b30140d4e4c4e1a9/anti_tsv/fixtures/config_parity/UPSTREAM.md), [implementation](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/bac5dc837974fdd71a7b8d71b30140d4e4c4e1a9/anti_tsv/change.py) and [tests](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/bac5dc837974fdd71a7b8d71b30140d4e4c4e1a9/tests/test_change.py).
- **[Simulate Learning](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/bac5dc837974fdd71a7b8d71b30140d4e4c4e1a9/research/simulate-learning.md)** asks how to develop practical judgement through simulated responsibilities. In [two model-review studies](https://github.com/starchaserhome2-sys/anti-tsv-workflows/blob/bac5dc837974fdd71a7b8d71b30140d4e4c4e1a9/research/README.md), both groups scored 10/10. The baseline left no room to demonstrate greater accuracy.
- **The Six Vessel** is my design for coordinating authority, planning, search and feedback. **Hermes–OMAS** explores delegation between specialists. A role can investigate a policy conflict while the owner retains the decision.
- **Benchline** examines how to measure the effect of an engineering environment. I designed a synthetic lending service, six conditions and a revision-specific acceptance method. Fifteen hosted attempts produced two draft edits, zero submissions and no independently verified repair. The main comparison remains open.

I direct this independent research, set requirements and make architecture, scope and acceptance decisions. AI assistants contributed substantially to research, implementation, testing, debugging and writing. The team roles are simulated. I’m interested in developer tooling, evaluation and agentic engineering opportunities in South Africa and internationally.
