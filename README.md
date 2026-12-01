# The thirteen-point case of the powerset partition game

[中文证明](中文证明.md) · [English proof (PDF)](proof.pdf) · [LaTeX source](proof.tex) · [C++ verifier](verify.cpp) · [Certificate](certificate.txt)

## Problem Statement

Partition all nonempty subsets of a finite nonempty set into $m$ nonempty blocks. Choose the first point freely. A block is active if it has a member meeting the chosen set. A later move selects a point from a member of an active block that is disjoint from the chosen set. Wiesner asks whether some terminal play activates at least $\lceil m/2\rceil$ blocks. [MathOverflow 455120](https://mathoverflow.net/questions/455120)

## Main Result

The conjecture holds for every ground set of size at most thirteen. The new finite certificate covers thirteen points with 25 through 125 blocks. It checks 2,406,567 profiles of minimum terminal covers, with 136,896,584 profile and block-count pairs passing the initial tests. The paper combines this certificate with the previous twelve-point and few-block results and derives the remaining high-block range for thirteen points. [Twelve-point certificate](https://github.com/Thaumy810975/powerset-partition-game-twelve) · [Few-block theorem](https://github.com/Thaumy810975/powerset-partition-terminal-covers) · [Density bound](https://github.com/Thaumy810975/powerset-partition-game-density)

## How to Verify

```sh
c++ -std=c++20 -O3 verify.cpp -o verify
./verify
./verify --direct
```

Compare each run with [certificate.txt](certificate.txt). Both runs end with `PASS: all thirteen-point cases with 25 through 125 blocks`. The second run independently enumerates the subset and trace counts in the single-block refinement. Both runs compare the number of profiles with an independent Burnside count. The verifier uses exact integers and the C++ standard library. Rebuild the English PDF with `tectonic proof.tex`.

## Proof Overview

A smallest cover by reachable terminal sets tags each point. Those tags restrict how blocks can be formed and how many witnesses for legal moves can exist. Harris's inequality controls the overlap between candidate block unions. It bounds the combined savings in the witness count by the expected maximum of independent trials. An integer recurrence evaluates the bound. The positive-association bound excludes the last 212 profile and block-count pairs. [Harris's inequality](https://doi.org/10.1017/S0305004100034241)

## AI Assistance Disclosure

Zhang Weizhi (Capital Medical University) directed the project. OpenAI Codex developed the bounds, wrote and ran the verifier, and drafted the materials. The proof and computation are available for independent reproduction. Independent human review has not been recorded.

The code is under the [MIT license](LICENSE). The text, PDF, and certificate are under [CC BY 4.0](LICENSE-CC-BY-4.0.txt).
