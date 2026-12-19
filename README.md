# clone-lin-maker-clipper-redo

Experimental **LIN** clone of MakerDAO / Sky `Clipper.redo` — the Dutch-auction
reset (`tic = now`, `top = rmul(feed, buf)`, and keeper `coin` only when
`tab >= chost AND mul(lot, feed) >= chost`).

**Proofs live in [kbelludoo/lin-open](https://github.com/kbelludoo/lin-open)** — this repo is the LIN copy only.

- **Upstream (hash-pinned, not vendored):** [sky-ecosystem/dss](https://github.com/sky-ecosystem/dss) `fa4f6630afb0624d04a003e920b0d71a00331d98`
  - `src/clip.sol` sha256 `1ea897fc0e8e0964a2e5098716d86fdcd93d11e0b2e4f65998eb1b7650d167de` blob `c43d8fff46a4ad225d1fa031b4b1de618345cba7`
  - License AGPL-3.0-or-later. This repository does **not** vendor the Solidity source.
- **LIN kernel:** [`src/lin_maker_clipper_redo.lin`](src/lin_maker_clipper_redo.lin) (identical to lin-open)
- **C11 oracle copy:** [`test/oracles/maker_clipper_redo_c11.c`](test/oracles/maker_clipper_redo_c11.c)
- **Transpilable kernel:** [`test/oracles/maker_clipper_redo_kernel.c`](test/oracles/maker_clipper_redo_kernel.c)
- **Proofs (lin-open only):** `examples/maker_clipper_redo/` and `make maker-clipper-redo-proof`
- **Class:** EXPERIMENTAL uint64-scale. Not mainnet uint256 rad/wad/ray. Not a production clipper replacement.

Named goldens (`WAD=1000`, `RAY=10000`):

| id | call | value |
|---|---|---|
| running(0) | usr==0 | **0** leftover of not-running-auction |
| running(1) | usr!=0 | **1** |
| stale(101,0,100) | age>tail exclusive | **1** |
| cheap(3999,10000,4000) | rdiv<cusp exclusive | **1** |
| stopped_ok(1) | isStopped(2) unlike kick isStopped(1) | **1** |
| stopped_ok(2) | breaker | **0** |
| anyone / auth | no auth unlike kick | **1 / 0** |
| kicks_inc | NO ++kicks unlike kick | **0** |
| reset_top(20000,11000) | rmul(feed,buf) | **22000** |
| coin tab>=chost | tip+wmul | **600** |
| coin tab=9999 | chost skip unlike kick always-pay | **0** |
| same_id(8) | no new id | **8** |
| mul(7e9,3e9) | overflow fail-close | **0** |

`usr` / `now` / `price` / `feed` are arguments (Solidity uses `sales[]`,
`block.timestamp`, `AbacusLike.price`, OSM peek, `vat.suck`).

## Reproduce proofs (in lin-open)

```
make maker-clipper-redo-proof
```

## Not claimed

Uint256 rad/wad/ray / mainnet Clipper.redo / OSM / Abacus / `vat.suck` host parity.
LIN replacing Maker, Sky, clipper, or the EVM. TVL or dollar savings. zk soundness.
`Clipper.kick` start (`++kicks` + auth + isStopped(1) + always-pay).
`Clipper.take` buy math. Hidden `sales[]` maps.
