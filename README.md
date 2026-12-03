# Propium ($PROP)

The PropAMM vault for Elysium. Quotes from HyperCore depth, hedges the inventory, keeps net delta low.

Every swap is priced at HyperCore mid plus the expected slippage of hedging that size, an inventory skew and a fee.
When inventory crosses a threshold, the vault sends one trade-only hedge order to HyperCore.

| Repo | What it is | Status |
|---|---|---|
| [propium-contracts](https://github.com/propium-labs/propium-contracts) | `PropiumVault`: ERC-4626 vault + Uniswap v4 hook, on-chain risk caps (Foundry, tests in CI) | Written and tested; deployment and audit In progress |
| [propium-feed](https://github.com/propium-labs/propium-feed) | Signed HyperCore price feed (EIP-712 `PriceUpdate`) + verifier CLI | Live at `https://dapp.propium.app/api/feed` |
| [propium-sdk](https://github.com/propium-labs/propium-sdk) | TypeScript SDK: pricing that matches the contract, feed client, hookData, vault reads | Usable against the live feed; vault reads need a deployed vault |

Hedging through Elysium's keeper lane depends on Elysium's ArbOS upgrade and is In progress. No audit has happened yet.

$PROP launched on Montra Markets (Elysium, chain id 99901) on 2026-12-03:
`0x1303418485dD9d4B794c34083C3BcCe38469CdDd` ([Montra](https://montramarkets.xyz/token/0x1303418485dD9d4B794c34083C3BcCe38469CdDd) · [chart](https://dexscreener.com/elysium/0x3dbf6ae981b019bde8a1886001d7793223916c38df98e57b5bf156bddda5e093)).
Other tokens on Elysium use the PROP symbol; this is the only Propium contract. The token is separate from the vault contract.

[Website](https://propium.app) · [App](https://dapp.propium.app) · [Docs](https://docs.propium.app) · [X](https://x.com/usepropium)
