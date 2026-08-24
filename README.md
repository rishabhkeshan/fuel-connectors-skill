# fuel-connectors-skill

A single, app-agnostic skill file for working with **Fuel wallet connectors** —
`@fuels/connectors`, `@fuels/react`, and BakoSafe multi-sig.

It's a consolidated reference covering:

- Vanilla-JS and React integration (`Fuel`, `FuelProvider`, `defaultConnectors`)
- The full `@fuels/react` hooks reference (connection, account, balance, network,
  transaction, provider/chain, contract-read, UI, utility hooks)
- The `FuelConnector` base interface and `ConnectorMetadata`
- Every connector type — Fuel Wallet, Fuelet, Burner, WalletConnect (EVM),
  Solana, and BakoSafe
- BakoSafe vault (multi-sig) setup, transaction flow, statuses, and service API
- Query keys / react-query cache management and common dApp patterns

## Usage

Drop `SKILL.md` into your agent's skills directory (e.g. `.claude/skills/fuel-connectors/SKILL.md`),
or read it directly as a reference.

> Synthesized from the official `@fuels/connectors` / `@fuels/react` docs and
> BakoSafe. Versions referenced in the skill: `@fuels/connectors` 0.43.2,
> `@fuels/react` 0.43.2, `bakosafe` 0.1.10 — check upstream for newer APIs.
