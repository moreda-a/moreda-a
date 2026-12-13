# Mohammadreza Daneshvaramoli

I'm a Computer Science PhD student at UMass Amherst. I study online algorithms and graph-based nearest neighbor search.

One question I work on is how much an algorithm should trust a forecast. In [online knapsack](https://proceedings.mlr.press/v267/daneshvaramoli25a.html), you have to accept or reject each item before you see the next one. We study how a single prediction can help you decide what to keep, and how much you can lose if it's wrong.

In our [NeurIPS 2026 paper](https://arxiv.org/abs/2610.38133), we show how adding auxiliary points to a graph can make nearest neighbor search faster in the worst case.

[Website](https://moreda-a.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=9kes09AAAAAJ) · [LinkedIn](https://www.linkedin.com/in/moredaa/)

## Research code

| Project | Experiments |
| --- | --- |
| [Online knapsack with predictions](https://github.com/moreda-a/OKP) · Python and C++ | [ICML 2025](https://github.com/moreda-a/OKP#experiment-guide) · Compare online decisions with the offline optimum on synthetic inputs, Bitcoin prices and Google cluster traces. |
| [Cooperative task assignment](https://github.com/moreda-a/cooperative-task-assignment) · Java | [ICCAR 2020](https://arxiv.org/abs/1910.12062) · How do agents choose goals without exchanging messages? Run the [22 benchmark instances](https://github.com/moreda-a/cooperative-task-assignment#instance-index). |
| [Multi-agent pathfinding](https://github.com/moreda-a/multi-agent-pathfinding) · Java | Follow 35 agents across a shared grid using [Monte Carlo tree search](https://github.com/moreda-a/multi-agent-pathfinding/blob/master/fmapf/src/main/MonteCarloTreeSearch.java), or explore our [Numberlink solver](https://github.com/moreda-a/numberlink-mcts). |

## Applied machine learning

- [Sensor anomaly detection](https://github.com/moreda-a/skab-anomaly-autoencoder) · I trained an autoencoder on normal pump operation. The [error plots](https://github.com/moreda-a/skab-anomaly-autoencoder#results) show why the detector can miss the start of a fault and keep raising alarms after it ends.
- [Support ticket triage](https://github.com/moreda-a/support-ticket-triage-bilstm) · A bidirectional LSTM classified German support tickets into 23 departments with [86.4% test accuracy](https://github.com/moreda-a/support-ticket-triage-bilstm/blob/main/results.txt).

## Programming competitions

I wrote Java bots with Team DOS. We won the [2016 Sharif AI Challenge](https://github.com/moreda-a/sharif-ai-challenge-2016) and finished [13th overall in MIT Battlecode 2019](https://github.com/moreda-a/mit-battlecode-2019) among more than 500 teams.
