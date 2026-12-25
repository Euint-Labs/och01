# OCH-01

octra circle-hosted nft standard, v1.2.

an OCH-01 nft is a token whose art is a single self-contained html renderer hosted in an octra circle. the renderer draws each piece from its on-chain seed, with no network and no stored image. the standard defines the contract interface clients read, the seed rule, circle hosting, the renderer rules, the metadata files and provenance.

## files
- `OCH-01_Octra_Circle-Hosted_NFT_Standard.md`: the specification.
- `och01.aml`: a reference contract.
- `conformance.mjs`: checks a deployed contract and its circles against the specification.
- `LICENSE`: MIT.

## conformance
```
node conformance.mjs <contract_address> [rpc_url]
```
the rpc defaults to `https://octra.network/rpc`. the checker tests the required interface, lists the optional methods a contract has, reads the renderer and metadata from the circles and checks the seed rule. it exits 0 when the contract conforms and 1 when it does not.

## reference collections
- Geodesics (GDSC): `octH9hzVMGgvCieiERVZGMfXvTa1FHGneESb28212yPPu6J`
- Pegasa (PEGA): `octHWfjg87B9Li57tgHc3d1ZKWYHY1ijwyFdvDNDTnSsY6o`

## related
- OCH-02, circle-hosted living nfts: github.com/Euint-Labs/och02
