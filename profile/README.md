[![Stein Chain: layer-1, post-quantum from genesis](banner.png)](https://steinchain.com)

## Stein Chain

Stein Chain is a layer-1 blockchain that is post-quantum from genesis. Every
signature on chain is ML-DSA (FIPS 204) or FN-DSA-512 (draft FIPS 206), and
every node re-verifies every block. Tokens and liquidity pools are native
transaction types, with no smart contracts.

To find out more, visit the **[official website](https://steinchain.com)**.

WARNING: Stein Chain runs today as a devnet with a single validator. Consensus
between validators and peer-to-peer networking are not built yet, and the
devnet can be reset. Do not use it for real value.

## Try the devnet

Watch blocks and transactions arrive on **[steinscan](https://steinscan.io)**,
the block explorer.

Create an account and send STEIN with the
**[browser wallet](https://wallet.steinchain.com)**. Keys are made and kept in
the browser.

## Documentation

The protocol, its security rules, measured performance and the roadmap are in
the **[protocol specification](https://github.com/steinchain/stein-chain/blob/main/docs/SPEC.md)**.

## Repositories

**[Stein Chain](https://github.com/steinchain/stein-chain)** is the node, the
`stein` command-line wallet and the explorer, written in Rust.

**[Stein Wallet](https://github.com/steinchain/stein-wallet)** is the browser
wallet.

**[Stein Agent](https://github.com/steinchain/stein-agent)** is a prototype
agent with a wallet of its own. It reads the chain through a node and signs
its own STEIN transfers, within limits its operator sets.

**[Open Agent Runtime](https://github.com/steinchain/open-agent-runtime)** is
the runtime the agent runs on: an open-source runtime for AI agents, and the
format they are written in. An agent is an ordinary JavaScript package.

## Follow

Updates are posted by **[@steinscan](https://x.com/steinscan)** on X and in the
**[Stein Chain channel](https://t.me/steinchain)** on Telegram.
