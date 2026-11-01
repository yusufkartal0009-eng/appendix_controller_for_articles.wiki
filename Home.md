# Repro Radar

Repro Radar runs the published code of a research paper in a sandbox, compares the numbers it produces with the numbers the paper claims, and gives a label with the reason for it. It is built to say how far a result can be trusted, and never to claim more than the evidence shows.

**Open the dashboard (a saved copy, nothing to install):** https://yusufkartal0009-eng.github.io/appendix_controller_for_articles/

## How it works

```mermaid
flowchart LR
    A["Paper and its public code"] --> B["Run in a Docker sandbox<br/>no network, read-only code,<br/>memory and time limits"]
    B --> C["Output of the run<br/>(numbers, logs, files)"]
    D["Claims of the paper<br/>quoted and accepted by a person"] --> E
    C --> E["Compare the numbers"]
    E --> F["Score in four tiers"]
    F --> G["Label and the reason for it"]
```

1. **Run.** The paper's code runs in a Docker sandbox.
2. **Extract.** The paper's own numerical claims are pulled out with a quote check. A person accepts each claim.
3. **Score.** Four tiers (below).
4. **Show.** A local dashboard shows the label (Verified, Partially Verified, Needs Review or Failed) and the reason for it.

## The score

```mermaid
pie showData title Weight of each tier in the total score (percent)
    "Tier 1: the code builds" : 35
    "Tier 2: the numbers agree with the claim" : 35
    "Tier 3: results are stable across seeds" : 15
    "Tier 4: the expected outputs exist" : 15
```

## What the dashboard shows

The list gives every paper a label and one line of reason. A grey score belongs to a failed run: it is not a measure of reproducibility.

![The dashboard list](https://raw.githubusercontent.com/wiki/yusufkartal0009-eng/appendix_controller_for_articles/images/dashboard-list.png)

A paper page shows the score of each tier, why the paper got its label, the claimed and the measured value, and the run log.

![A paper page](https://raw.githubusercontent.com/wiki/yusufkartal0009-eng/appendix_controller_for_articles/images/dashboard-paper.png)

## What it covers, and what it does not

```mermaid
flowchart TD
    QIs the paper a fit?
    Q -->|"result comes from code,<br/>code is public,<br/>a number is stated"| Y["Yes: it can be checked"]
    Q -->|"laboratory experiment, pure theory,<br/>survey, no released code"| N["No: out of scope"]
    Q -->|"needs a GPU"| G["Left out so far,<br/>which biases the sample"]
```

## What was found

- On a known example the decision follows the numbers, as designed.
- One real case is close (paper claims 0.459, the run gave 0.473, a difference of 3.05 %). Its label is Verified, but it rests on one claim and one number, so it is not called a confirmed reproduction.
- Across 240 automatic runs of README commands, no result was confirmed against a paper's own table. This is a finding about README commands, not a success rate.
- In the first pilots, 4 of 24 attempts ran to a result. The usual cause of failure was not the science:

```mermaid
pie showData title Outcome of the 24 pilot attempts
    "Missing dependency" : 9
    "Data not accessible" : 5
    "Out of memory" : 4
    "Ran to a result" : 4
    "Timeout" : 1
    "Ran without its dependencies" : 1
```

The sample is small and selected (12 papers). No cloud service and no real language model were used to produce the results. The test suite has about 1,700 tests.

## Run it yourself

```
python -m src.web --demo
```

This builds the demo database from the stored runs, starts the dashboard on `127.0.0.1` and opens the page. See the [Dashboard guide](Dashboard-Guide).

## Links

- [README](https://github.com/yusufkartal0009-eng/appendix_controller_for_articles/blob/main/README.md)
- [Dashboard guide](Dashboard-Guide)
- [Dashboard preview](https://yusufkartal0009-eng.github.io/appendix_controller_for_articles/)
