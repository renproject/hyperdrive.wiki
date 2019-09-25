Welcome to the Hyperdrive wiki!

Hyperdrive is an implementation of a [Byzantine fault tolerant](https://en.wikipedia.org/wiki/Byzantine_fault) consensus algorithm designed for [secure multi-party computations](https://en.wikipedia.org/wiki/Secure_multi-party_computation). It is based on the algorithm described in ["the lastest gossip on BFT consensus"](https://arxiv.org/pdf/1807.04938.pdf) by Buchman et al. with modifications for interactive execution and sharding.

Hyperdrive does not specify the layout/encoding of transactions, execution plans, or states. It does not specify persistent storage requirements or networking requirements. The implementation