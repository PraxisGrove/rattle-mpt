# rattle-mpt

Ethereum-compatible Modified Merkle Patricia Trie (`MptTrie` with HP nibbles, RLP nodes, Keccak-256 & inclusion/non-inclusion proofs) & 256-level `Smt256` Sparse Merkle Tree — part of the `PraxisGrove` Pure-Rattle extended standard library (`rattle-stdx`).

## Targets

- `//rattle_mpt`: Pure-Rattle library targeting `x86_64-linux`.
- `//rattle_mpt_test`: Unit test suite.
- `formal/src/Lib.antt`: Mechanized AnTT formal verification suite (checked by both `antt` fast kernel and `antt-core` Aeneas-proved kernel).

## License

Apache-2.0
