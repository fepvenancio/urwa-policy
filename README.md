# uRWA Policy Interface

A draft ERC and its reference implementation. The ERC defines how an [ERC-7943](https://eips.ethereum.org/EIPS/eip-7943) (uRWA) token hands its compliance decisions to a separate policy contract:

- **Movements.** For every movement of its balances, the token builds a `TransferContext`, labelled with the authority under which the movement happens: `TRANSFER`, `EXECUTED`, `FORCED`, `MINT` or `BURN`.
- **Decisions.** The token asks the policy for a `bytes32` decision before any balance changes. `keccak256("TRANSFER_OK")` permits; every other value, zero included, rejects.
- **Pre-flight.** The same policy answers the token's ERC-7943 `canSend`, `canReceive` and `canTransfer`. `canTransfer` must give the same decision as the transfer, mint or burn it predicts, leaving the base standard's validations and access control aside.
- **State.** A policy that keeps state observes completed movements through an authenticated `afterTransfer`.

**Status:** ERC-8473 is a Draft, published at [eips.ethereum.org/EIPS/eip-8473](https://eips.ethereum.org/EIPS/eip-8473) since [ethereum/ERCs#2128](https://github.com/ethereum/ERCs/pull/2128) merged on 2026-11-27. It can still change. Nothing here is audited.

A guide with user stories and diagrams, and the draft rendered as a page, are at [fepvenancio.github.io/urwa-policy](https://fepvenancio.github.io/urwa-policy/).

## Layout

| Path | What it is |
|---|---|
| [`erc/eip-draft_urwa_policy.md`](erc/eip-draft_urwa_policy.md) | The ERC draft, in EIP-1 format |
| [`contracts/interfaces/`](contracts/interfaces) | `IERC8473Policy` and `IERC8473` (normative); ERC-7943's fungible interface, copied verbatim; the examples' interfaces |
| [`contracts/example/`](contracts/example) | `ExampleToken` (ERC-20 + ERC-7943 through this ERC), `ExampleExecutorToken` (the same token with a settlement channel for signed instructions) and `ExamplePolicy` (allowlist + holder cap), each with its unit tests |
| [`contracts/test/`](contracts/test) | Conformance and integration tests, faulty policies used by them, and test helpers |
| [`scripts/check-erc.py`](scripts/check-erc.py) | Checks that the draft's Solidity blocks match `contracts/`, and that its links and header follow EIP-1 |
| [`scripts/build-erc-assets.sh`](scripts/build-erc-assets.sh) | Assembles `erc/assets/eip-8473/` for a pull request to ethereum/ERCs |

## Commands

The lockfile records forge-std as `git+ssh`. Without a GitHub SSH key, run this first, as CI does:

```bash
git config --global url."https://github.com/".insteadOf "ssh://git@github.com/"
```

Then:

```bash
npm ci --ignore-scripts
```

```bash
npm test
```

| Command | What it does |
|---|---|
| `npm test` | All Solidity tests (unit, integration, fuzz) |
| `npm run test:isolated` | The same tests with a fresh EVM per call |
| `npm run lint:sol` | solhint, zero warnings allowed |
| `npm run fmt` / `npm run fmt:check` | `forge fmt` with the Wonderland profile in `foundry.toml` |
| `slither .` | Static analysis (configuration in `slither.config.json`) |
| `npm run check:erc` | Draft and code in sync; add `-- --online` to confirm every linked ERC exists |
| `npm run erc:assets` | Builds `erc/assets/eip-8473/` |

Tooling: Hardhat 3, Solidity 0.8.30 (EVM `cancun`), OpenZeppelin Contracts 5.6.1, forge-std. The ERC interfaces compile from Solidity 0.8.20. The example token needs 0.8.28, for transient storage.

## Licence

- **Contracts** (`contracts/`): [CC0 1.0](erc/LICENSE). They are the ERC's assets, and the ERC editors require assets to be in the public domain like the ERC itself. The copy of ERC-7943's interface (`contracts/interfaces/IERC7943Fungible.sol`) was already CC0.
- **Scripts, site and configuration**: [MIT](LICENSE).
- **ERC draft** (`erc/`): [CC0 1.0](erc/LICENSE), as EIP-1 requires of every ERC.
