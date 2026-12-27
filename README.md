<img src="docs/banner.svg" alt="Mutation Optimizer" width="100%">

A small compiler that improves arithmetic programs by trying code mutations, checking that the output stays the same, and keeping the best version. It has a command-line tool and a browser app.

**[How it works](#how-it-works)** · **[Mutation rules](#mutation-rules)** · **[Results](#results)** · **[Run it](#run-it)**

![Browser app](docs/input.png)

## How it works

```mermaid
flowchart LR
    A[Source code] --> B[Parser]
    B --> C[Three-address code]
    C --> D[Try every mutation]
    D --> E{Same output?}
    E -->|No| F[Reject]
    E -->|Yes| G[Keep the best]
    G -->|repeat until nothing improves| D
```

The browser app can also ask a language model (Gemini, OpenAI or a local Ollama model) for a simpler version. AI suggestions must pass the same output checks before they are used.

## Mutation rules

| Rule | Change |
|---|---|
| M1 | `x + 0` becomes `x` |
| M2 | `x * 1` becomes `x` |
| M3 | Evaluate constant expressions |
| M4 | `x * 2` becomes `x + x` |
| M5 | Remove dead assignments |
| M6 | Reuse a repeated expression |
| M7 | Propagate known constants |
| M8 | Swap independent instructions |

## Results

From the saved run on the included set of 252 generated programs:

| Measure | Result |
|---|---|
| Programs matching the original output on stored inputs | 252 of 252 |
| Candidates generated and checked | 1,924 |
| Average weighted-cost reduction | 30.83% |

Weighted cost combines instruction count (40%), arithmetic operations (30%), temporaries (20%) and interpreter time (10%). It is not a measure of native speed. Numbers vary slightly between runs because interpreter time is part of the cost.

![Benchmark dashboard](docs/dashboard.png)

## Run it

You need Python 3.10 or newer. There is nothing else to install.

```bash
unzip mutation_optimizer_complete.zip
cd mutation_optimizer
python3 app.py                                # browser app at http://127.0.0.1:8000
python3 optimizer.py --out results/my-run     # full benchmark
python3 -m unittest discover -s tests         # 30 tests
```

## Limitations

- The language supports assignments, `print`, integers, variables, parentheses, `+`, `-` and `*`. It has no loops, branches or division.
- Matching outputs on test inputs is evidence, not proof, that two programs are equivalent.
- The search is greedy, so it may not find the best possible program.

## Authors

Built by a team of four students for a Compiler Design lab at VIT Vellore.
