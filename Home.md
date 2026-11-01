# Repro Radar

Repro Radar runs the published code of a research paper in a sandbox, compares the numbers it produces with the numbers the paper claims, and gives a label with the reason for it. It is built to say how far a result can be trusted, and never to claim more than the evidence shows.

**Open the dashboard (a saved copy, nothing to install):** https://yusufkartal0009-eng.github.io/appendix_controller_for_articles/

## How it works

1. **Run.** The paper's code runs in a Docker sandbox: no network, read-only code, memory and time limits.
2. **Extract.** The paper's own numerical claims are pulled out with a quote check. A person accepts each claim.
3. **Score.** Four tiers, weighted 0.35, 0.35, 0.15 and 0.15: the code builds; the numbers agree with the claim; results are stable across seeds; the expected outputs exist.
4. **Show.** A local dashboard shows a label (Verified, Partially Verified, Needs Review or Failed) and the reason for it.

## What it covers, and what it does not

It is for papers whose result comes from code, whose code is public, and which state a number. It does not apply to laboratory experiments, pure theory, surveys, or papers without released code. Papers that need a GPU were left out so far, which biases the sample.

## What was found

- On a known example the decision follows the numbers, as designed.
- One real case is close (paper claims 0.459, the run gave 0.473, a difference of 3.05 %). Its label is Verified, but it rests on one claim and one number, so it is not called a confirmed reproduction.
- Across 240 automatic runs of README commands, no result was confirmed against a paper's own table. This is a finding about README commands, not a success rate.
- In the first pilots, 4 of 24 attempts ran to a result. The usual causes were a missing library, data that could not be reached, or too little memory.

No cloud service and no real language model were used to produce the results. The test suite has about 1,700 tests.

## Run it yourself

```
python -m src.web --demo
```

This builds the demo database from the stored runs, starts the dashboard on `127.0.0.1` and opens the page. See the [Dashboard guide](Dashboard-Guide).

## Links

- [README](https://github.com/yusufkartal0009-eng/appendix_controller_for_articles/blob/main/README.md)
- [Dashboard guide](Dashboard-Guide)
- [Dashboard preview](https://yusufkartal0009-eng.github.io/appendix_controller_for_articles/)
