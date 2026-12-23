# Advent of Code 2026 (Obfusku)

Case study of the Obfusku esolang (1.1.0): how far does it get on Advent of Code 2026? Mirror of `advent-code-2026-rust`.

```bash
obfusku run src/bin/day01.obk < inputs/day01.txt
```

Each file first asserts some of the original examples (`Failure("assertion", …)` if one breaks), then solves the input. The trailing `∅` is the value of the last binding, which `run` always prints.

## Result

All 12 days run and give the same answers as the Rust solutions (day 12 has part 1 only, as the original does). No puzzle was impossible to express; the cost is **speed**.

## Benchmark

Wall time of the whole program, on one macOS machine (best of 3 runs; one run for days 09 and 10; Rust: best of 5).

| Day | Puzzle | Obfusku | Rust | Slowest phase |
| --- | --- | ---: | ---: | --- |
| 01 | most and least frequent IDs | 8 ms | 2 ms | — |
| 02 | six-colour cycle | 6 ms | 2 ms | — |
| 03 | axis-aligned and rotated squares | 669 ms | 3 ms | part 2 |
| 04 | minimum period of a gappy barcode | 578 ms | 19 ms | part 2 (joined string) |
| 05 | the microwave | 473 ms | 3 ms | part 2 (closure to 9999) |
| 06 | rebuild the light grid | 37 ms | 2 ms | parse graph |
| 07 | coordinates from a linear system | 370 ms | 6 ms | elimination, parse included |
| 08 | the 10^14 password | 4 ms | 2 ms | — |
| 09 | PCB traces | 196.2 s | 201 ms | part 2 (backtracking) |
| 10 | robot cats to shelters (A*) | 19.8 s | 129 ms | part 2 of region 5 |
| 11 | single-register machine (both parts) | 1.9 s | 11 ms | part 2 |
| 12 | recursive workshop (part 1 only, as in the original) | 3.8 s | 16 ms | 9 expansion levels (Dijkstra) |

## Where the time goes

- **Day 09, part 2 (189 s).** About 730 search nodes, each running a biconnectivity DFS (~186 ms) and a premature-loop check (~126 ms), measured on the initial board. `pick` is 9 ms and one propagation after a guess is 0.25 ms.
- **Day 09, part 1 (9.2 s).** A single constraint propagation over ~19k cells.
- **Day 10 (19.8 s).** Part 2 of region 5 is 12.3 s: 155,155 states popped. Region 2 (12 robots) is next.
- **Day 12 (3.8 s).** Thousands of Dijkstra runs on a pairing heap written in Obfusku.
- **Day 11, part 2 (2.0 s).** Interval sets of up to 123,202 entries.

The common factor is a tree-walking interpreter plus persistent collections: every update allocates.

## Limits found

In the code, `// LIMIT:` says what Obfusku lacked and `// BOTTLENECK:` marks the slow snippet.

| Missing | Days | Workaround |
| --- | --- | --- |
| Priority queue | 10, 12 | `Map` buckets; hand-written pairing heap |
| `u128` / `i128` | 05, 07, 11 | 64-bit `Int`, smaller prime, `i64` bounds |
| In-place array writes | 09, 12 | Persistent `⊙` |
| Loops (`while`/`for`) | all | Recursion with state records |
| Tuples | most | One named type per pair |
| Sort with comparator | 01 | Composite `Int` key |
| Binary search | 03 | Linear scan |
| Newline as terminator | 09 | A line starting with `[` or `(` joins the previous expression |
| Inference through `✚` in lambdas | 03, 04, 05 | Annotate the parameters |
| Formatter keeping inline comments | — | `obfusku fmt` moves comments inside a function above it, so these files are not run through it |

Not ported (a choice, not a language limit): the NTT route of day 04, `solve_direct` (test-only) of day 12, and part of the original tests.

## Phases per day

Measured inside the program with `⌁↓⧖` (monotonic clock).

### Day 01

| Phase | Time |
| --- | ---: |
| parse lines | 1.5 ms |
| count frequencies | 2.1 ms |
| sort + products | 0.3 ms |

### Day 02

| Phase | Time |
| --- | ---: |
| parse colours | 0.4 ms |
| part 1 | 0.3 ms |
| part 2 | 0.4 ms |

### Day 03

| Phase | Time |
| --- | ---: |
| parse grid | 6.5 ms |
| part 1 | 10.8 ms |
| part 2 **(slowest)** | 655 ms |

### Day 04

| Phase | Time |
| --- | ---: |
| part 1 (every line) | 31 ms |
| part 2 (joined string) **(slowest)** | 548 ms |

### Day 05

| Phase | Time |
| --- | ---: |
| parse buttons | <0.1 ms |
| part 1 (3 presses) | 0.3 ms |
| part 2 (closure to 9999) **(slowest)** | 286 ms |

### Day 06

| Phase | Time |
| --- | ---: |
| parse graph **(slowest)** | 16.5 ms |
| rebuild grid | 12.5 ms |
| part 1 | <0.1 ms |
| part 2 | 3.0 ms |

### Day 07

| Phase | Time |
| --- | ---: |
| elimination, parse included **(slowest)** | 368 ms |
| read both answers | <0.1 ms |

### Day 08

| Phase | Time |
| --- | ---: |
| part 1 | 0.1 ms |
| part 2 | 0.3 ms |

### Day 09

| Phase | Time |
| --- | ---: |
| part 1 (one propagation pass) | 9.2 s |
| part 2 (backtracking) **(slowest)** | 189 s |

### Day 10

| Phase | Time |
| --- | ---: |
| region 1 (4 robots) part 1 / part 2 | 24 ms / 103 ms |
| region 2 (12 robots) part 1 / part 2 | 0.9 s / 3.0 s |
| region 3 (5 robots) part 1 / part 2 | 54 ms / 1.0 s |
| region 4 (3 robots) part 1 / part 2 | 39 ms / 1.7 s |
| region 5 (2 robots) part 1 / part 2 **(slowest)** | 95 ms / 12.3 s |

### Day 11

| Phase | Time |
| --- | ---: |
| part 1 | 0.9 ms |
| part 2 **(slowest)** | 2.0 s |

### Day 12

| Phase | Time |
| --- | ---: |
| parse + door BFS | 60 ms |
| 9 expansion levels (Dijkstra) **(slowest)** | 3.8 s |
