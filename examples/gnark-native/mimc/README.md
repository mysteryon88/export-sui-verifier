# Gnark Native MiMC Example

This example contains native Gnark Groth16 artifacts for proving knowledge of a MiMC preimage whose digest equals a public hash.

- Private input: `PreImage = 500304`
- Public input: `Hash`
- Curves: BN254 and BLS12-381

Artifacts were generated with Gnark v0.15.0 for both curves.

Regenerate native Gnark JSON and binary artifacts from the repository root:

```sh
GOWORK=off go -C examples/gnark-native run ./mimc
```

Regenerate one curve only:

```sh
GOWORK=off go -C examples/gnark-native run ./mimc -curve bn254
```

Generate and test a Sui verifier from native Gnark JSON:

```sh
cargo run -- \
  --vk examples/gnark-native/mimc/artifacts/bn254/verification_key_gnark.json \
  --proof examples/gnark-native/mimc/artifacts/bn254/proof_gnark.json \
  --public examples/gnark-native/mimc/artifacts/bn254/public.json \
  --out .tmp/generated/gnark_mimc_bn254_json \
  --force \
  --run-sui-test
```

Generate and test a Sui verifier from native Gnark binary artifacts:

```sh
cargo run -- \
  --vk examples/gnark-native/mimc/artifacts/bls12381/verification_key.bin \
  --proof examples/gnark-native/mimc/artifacts/bls12381/proof.bin \
  --public examples/gnark-native/mimc/artifacts/bls12381/public.json \
  --out .tmp/generated/gnark_mimc_bls12381_bin \
  --force \
  --run-sui-test
```

The parent module requires Go 1.26.0 or newer and selects the patched Go 1.26.11 toolchain. Its `golang.org/x/crypto` dependency is updated to 0.59.0; use a current vulnerability scanner, for example `GOWORK=off go run golang.org/x/vuln/cmd/govulncheck@v1.9.0 -test ./...` from the parent module.
