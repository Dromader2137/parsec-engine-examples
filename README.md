# Parsec Engine example project

## Running

To run normally (with on-demand asset cooking):
```
cargo run
```

To run normally (without on-demand asset cooking):
```
cargo run --release
```

To run offline asset cooking:
```
PARSEC_COOK_ASSETS=1 cargo run
```
