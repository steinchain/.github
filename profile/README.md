<p align="center">
  <a href="https://steinchain.com"><img src="banner.png" alt="Stein Chain: layer-1, post-quantum from genesis" width="100%"></a>
</p>

# Stein Chain

Stein Chain is a layer-1 blockchain that is post-quantum from genesis. Every
signature on chain is ML-DSA (FIPS 204) or FN-DSA-512 (draft FIPS 206), and
every node re-verifies every block. Tokens and liquidity pools are native
transaction types, with no smart contracts.

It runs today as a **devnet** with a single validator. Consensus between
validators and peer-to-peer networking are not built yet, and the devnet can
be reset: do not use it for real value.

| | |
|---|---|
| Home page | [steinchain.com](https://steinchain.com) |
| Block explorer | [steinscan.io](https://steinscan.io) |
| Browser wallet | [wallet.steinchain.com](https://wallet.steinchain.com) |
| Updates | [@steinscan on X](https://x.com/steinscan) |

## Code

- [stein-chain](https://github.com/steinchain/stein-chain): the node, the
  `stein` command-line wallet and the explorer, in Rust. Start with the
  [protocol specification](https://github.com/steinchain/stein-chain/blob/main/docs/SPEC.md).
- [stein-wallet](https://github.com/steinchain/stein-wallet): the browser
  wallet. Keys are made and kept in the browser.
- [stein-agent](https://github.com/steinchain/stein-agent): a prototype agent
  with a wallet of its own. It reads the chain through a node and signs its
  own STEIN transfers, within limits its operator sets.
