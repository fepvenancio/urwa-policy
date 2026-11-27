# The ERC draft

[`eip-draft_urwa_policy.md`](eip-draft_urwa_policy.md) is the draft of ERC-8473. [Pull request 2128](https://github.com/ethereum/ERCs/pull/2128) merged a copy into ethereum/ERCs on 2026-11-27, as `ERCS/erc-8473.md` with assets in `assets/erc-8473/`, and it is published at [eips.ethereum.org/EIPS/eip-8473](https://eips.ethereum.org/EIPS/eip-8473). A change lands here first, then goes to ethereum/ERCs in a new pull request. The draft carries EIP-1's CC0 waiver, and [`LICENSE`](LICENSE) in this folder holds the CC0 text.

## Keeping it in sync

- The Solidity blocks in the draft are copies of `contracts/interfaces/IERC8473Policy.sol`, `contracts/interfaces/IERC8473.sol`, and the `_update`, `_move` and `_permits` functions of `contracts/example/ExampleToken.sol`.
- `npm run check:erc` fails when any of them drifts. CI runs it on every push to `main` and on every pull request.
- When an interface changes, update the draft in the same change. Selectors, interface identifiers and test cases are pinned in `contracts/test/ERC8473.t.sol` and the unit tests beside the examples.

## Building the assets

- `npm run erc:assets` copies `contracts/interfaces/`, `contracts/example/` and `contracts/test/` into `erc/assets/eip-8473/contracts/`, leaving out the 0.8.20 build probe.
- The draft's asset links (`../assets/eip-8473/...`) point at this folder's contents once it is copied into ethereum/ERCs, and do not resolve in this repository. The folder is gitignored.
- The assets are CC0 1.0, like the ERC, as the editor's review of pull request 2128 required.
