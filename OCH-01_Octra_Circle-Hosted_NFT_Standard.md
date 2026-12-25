# OCH-01: octra circle-hosted nft standard (v1.2)

euint labs. GDSC methods are canonical.

canonical reference: **Geodesics (GDSC)** `octH9hzVMGgvCieiERVZGMfXvTa1FHGneESb28212yPPu6J`, the first circle-hosted nft on octra. every method name and shape below is taken verbatim from the deployed GDSC contract. reference implementation: `och01.aml` in this folder (the GDSC contract, generalized).

an octra circle-hosted nft (OCH) is a self-contained on-chain program that lives in an octra circle and renders itself from its seed. it is:
- deterministic: same seed gives an identical render everywhere, forever.
- self-contained: one html file, zero network, no external or sibling files.
- live: animates / evolves / reacts / keeps chain time.
- verifiable: seed, circles, and provenance are all on-chain.

## programs

mainnet now deploys new code as AML 2.0 `program`s (`program_deploy`). classic `contract`s such as GDSC and Pegasa keep working and stay conformant. for a collection deployed as a program:

- the node publishes the source and its FV report with every program deploy.
- views are readable across programs. a program reads another collection's `view fn` through a linked call: compile with `octra_compileAml` and `calls: [{ address, method, inputs, output }]`. the result comes back as a string. classic contracts need cross-contract mirrors instead (see contract interface).
- arguments are typed. `contract_call` on a program refuses a numeric string where a `u64` is declared, and refuses the zero address `oct1111…` as an address argument, with `invalid program parameter at index N`. send integers as json numbers and real addresses.
- an address the program never wrote is not the zero address. `get_approved` returns the zero address when nothing is approved. inside the program, test addresses with `is_address`.
- a program's native owner, shown as `owner` in `octra_programInfo`, can replace its code with `program_upgrade`. state is kept. native ownership moves with `program_owner` offer then accept, and ends with renounce. it is separate from `get_owner`, which runs the admin methods below.
- a linked call is pinned to the target's `code_hash` from `octra_programInfo`. after an upgrade, programs linked to the old code fail until they are relinked. a collection announces its upgrades. integrators watch `code_hash`.

## terminology

- contract: the OCH-01 contract holding the ledger (owners, supply, seeds).
- renderer circle: public octra circle hosting the single self-contained `index.html`.
- metadata circle: public octra circle hosting `/<id>.json`, `/collection.json`, `/traits.json`, and optional `avatar.png` / `banner.png`.
- seed: the deterministic per-token value that fully defines a piece, derived as shown below.
- token ids run `0 .. get_next_id()-1`.

## contract interface

GDSC signatures. the standard covers what wallets, marketplaces and explorers read.

### required

ownership core:
```
fn transfer(to: address, token_id: u64): bool
fn approve(spender: address, token_id: u64): bool
fn transfer_from(from_addr: address, to: address, token_id: u64): bool
view fn owner_of(token_id: u64): address
view fn balance_of(addr: address): u128
view fn get_approved(token_id: u64): address
view fn token_uri(token_id: u64): string
```

collection info:
```
view fn get_name(): string
view fn get_symbol(): string
view fn get_total_supply(): u128
view fn get_next_id(): u64
```

living / circle:
```
view fn seed_of(token_id: u64): string
view fn get_renderer_circle(): address
view fn get_metadata_circle(): address
```

### optional

clients read these when present and must work without them. a collection that has one uses the exact signature.

collection info:
```
view fn get_decimals(): u64
view fn get_max_supply(): u128
view fn get_max_per_wallet(): u64
view fn get_owner(): address
```

provenance (recommended, see provenance):
```
view fn get_provenance(): string
view fn is_provenance_locked(): u64
```

royalty (recommended for marketplaces):
```
view fn royalty_info(token_id: u64, sale_price: u128): (address, u128)
view fn royalty_of(token_id: u64): u128
view fn creator_of(token_id: u64): address
view fn get_royalty_recip(): address
view fn get_royalty_bps(): u128
```

mint price, when a client shows a mint button:
```
view fn get_mint_price(): u128
```
raw units, read live, never hardcoded client-side.

### outside this standard

minting and administration are up to each collection. `och01.aml` is one complete implementation.

a classic `call()` into a `view fn` returns 0, so a classic contract whose ledger other contracts read mirrors those views as plain `fn`s, for example `fn owner_of_call(token_id: u64): address`. programs read views directly (see programs) and need none.

## seed

```
seed_of(id) = digest_sha256( SEED_SALT + ":" + to_string(id) )
```
lowercase hex. `SEED_SALT` is a fixed per-collection string sealed at deploy (GDSC: `Geodesics:v1`). the seed is the sole source of a piece's identity. clients may compute it off-chain or read `seed_of`.

## circle hosting

- both circles are public: `privacy_class: "public"`, `resource_mode: "public_resources"`.
- renderer circle: exactly one asset, `/index.html`.
- metadata circle: `/<id>.json` per token and `/collection.json`; optional `/traits.json`, `/avatar.png` (1000x1000), `/banner.png` (1400x400).
- read with `octra_circleAsset(circle, path)` -> `{ body_b64, content_type }`. one asset per `circle_asset_put` tx.

## the renderer

one self-contained html file that must:
- render deterministically from `?seed=<hex>` (required) and `&i=<id>` (optional, for serial-varying pieces).
- make zero network requests and load no external or sibling files. wallet iframes may block subresources and network, so everything is embedded as data uris.
- produce an identical still and motion for a given seed on any renderer, forever.
- respect `prefers-reduced-motion`; pause on `visibilitychange`.

`animation_url` = `image` = `external_url` = `oct://<renderer_circle>/index.html?seed=<seed>&i=<id>`.

## metadata

token, `/<id>.json`. `name` is a display name; a number in it is the 1-based position (Geodesics I: `Geodesic #1` for id 0):
```json
{
  "name": "<display name>",
  "description": "<collection description>",
  "image":         "oct://<renderer>/index.html?seed=<seed>&i=<id>",
  "animation_url": "oct://<renderer>/index.html?seed=<seed>&i=<id>",
  "external_url":  "oct://<renderer>/index.html?seed=<seed>&i=<id>",
  "rarity": { "rank": 0, "score": 0 },
  "attributes": [ { "trait_type": "T", "value": "V" } ]
}
```

`/collection.json`. `name` and `symbol` are required. the other fields are recommended; `contract_address`, when present, must be this contract:
```json
{
  "name": "...", "symbol": "...", "max_supply": 0,
  "render_type": "living",
  "contract_address": "oct...", "renderer_circle": "oct...", "metadata_circle": "oct...",
  "image": "oct://<metadata>/avatar.png", "banner": "oct://<metadata>/banner.png",
  "creators": [ { "address": "oct...", "name": "..." } ]
}
```

`/traits.json` is optional, used by marketplaces and explorers for rank and filtering. either shape works:
- keyed by token id: `{ "<id>": { "attributes": [...], "seed": "..." } }`
- a list: `{ collection, supply, seedSalt, scoredTraits[], frequencies{}, tokens:[{id,seed,rank,score,traits{}}] }`

## provenance

recommended. `get_provenance()` is a `sha256` over the concatenated renderer plus all token/collection/traits files, set and locked before the first mint. anyone recomputes from the circles and confirms immutability and the on-chain match. classic contracts may expose the aml source with `contract_source` / `contract_verify`. programs always publish it.

## adopter integration

one integration serves every OCH-01 collection:
- wallets: render `animation_url` in an iframe. single self-contained file, no subresource fetch.
- marketplaces: `collection.json` for identity + avatar/banner, `traits.json` for rank/filters, `owner_of` / `get_total_supply` / `get_next_id` for the ledger, `royalty_info` for fees.
- explorers: decode the getters above, list from `collection.json`.

## conformance

- the required interface with the exact signatures. optional methods, when present, use the exact signatures too.
- `seed_of` derived as `digest_sha256(SALT:id)`.
- renderer single-file, deterministic, network-free.
- circles and metadata as specified.

the checker also reports optional methods and provenance. they never fail a run.

run the checker: `node conformance.mjs <contract> [rpc]`.

## example: Geodesics I, token 0

read from mainnet. `contract_call` returns each value as `{"result": "<value>"}`, integers as strings.

```
contract_call("octH9hzVMGgvCieiERVZGMfXvTa1FHGneESb28212yPPu6J", "seed_of", [0], null)
  -> "e205045f240eb1461d55e823fdcac4c50ca6f7abd8aae02f1d6be2729341504e"
contract_call(..., "token_uri", [0], null)
  -> "oct://octFLebJntEbUM49DHxLvu8yXN2sys5fAoFy1hez3zPiaYD/0.json"
contract_call(..., "get_renderer_circle", [], null)
  -> "octJCnaosyWNgEMmK8KaRWZXGcMMa5qKYKi3MSgc7vsAo5r"
contract_call(..., "get_total_supply", [], null)
  -> "144"
contract_call(..., "owner_of", [0], null)
  -> "oct…"
```

seed check: `sha256("Geodesics:v1:0")` = `e205045f…504e` = `seed_of(0)`.

`octra_circleAsset("octFLebJntEbUM49DHxLvu8yXN2sys5fAoFy1hez3zPiaYD", "/0.json")`, abridged:
```json
{
  "name": "Geodesic #1",
  "image": "oct://octJCnaosyWNgEMmK8KaRWZXGcMMa5qKYKi3MSgc7vsAo5r/index.html?seed=e205045f240eb1461d55e823fdcac4c50ca6f7abd8aae02f1d6be2729341504e",
  "animation_url": "oct://octJCnaosyWNgEMmK8KaRWZXGcMMa5qKYKi3MSgc7vsAo5r/index.html?seed=e205045f240eb1461d55e823fdcac4c50ca6f7abd8aae02f1d6be2729341504e",
  "attributes": [
    { "trait_type": "Form", "value": "Crystal" },
    { "trait_type": "Gamut", "value": "Lichen" },
    { "trait_type": "Finish", "value": "Frosted" }
  ]
}
```

## reference collections

- Geodesics (GDSC): `octH9hzVMGgvCieiERVZGMfXvTa1FHGneESb28212yPPu6J`, salt `Geodesics:v1`.
- Pegasa (PEGA): `octHWfjg87B9Li57tgHc3d1ZKWYHY1ijwyFdvDNDTnSsY6o`, salt `Pegasa:v1`.
