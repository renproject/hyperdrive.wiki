Welcome to the `🤖 hyperdrive` wiki!

Hyperdrive is an implementation of a [Byzantine fault tolerant](https://en.wikipedia.org/wiki/Byzantine_fault) consensus algorithm designed for [secure multi-party computations](https://en.wikipedia.org/wiki/Secure_multi-party_computation). It is based on the algorithm described in ["the lastest gossip on BFT consensus"](https://arxiv.org/pdf/1807.04938.pdf) by Buchman et al. with modifications for interactive execution and sharding.

Hyperdrive assumes the existence of a peer-to-peer networking that can broadcast messages to all peers, and a storage device that can persist data to disk, but it does not specify how these functionalities are implemented. In practice, [`🌪 airwave`](https://github.com/renproject/aw) is used for peer-to-peer networking, and [`📦 kv`](https://github.com/renproject/kv) is used for cached persistent storage.

Checkout the [architecture](https://github.com/renproject/hyperdrive/wiki/Architecture) page for an overview of the different packages in this repository. 