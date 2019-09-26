Consensus proceeds as described in ["the latest gossip on BFT consensus"](https://arxiv.org/pdf/1807.04938.pdf) with some small modifications.

## Proposing

```
// TODO: Formalise this description.
```

In Hyperdrive, propose messages are expected to include a `lastCommit`. Parent blocks are not validated when validating the `lastCommit` because the `lastCommit` includes the proposal and 2f+1 precommits to that proposed block. This implies that 2f+1 replicas have already verified the parent block and it is assumed that the number of adversaries is less than or equal to f.