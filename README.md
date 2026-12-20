# Freqtrade in Rattle · Backtesting lab

**[What did those trades cost?](https://henryzhangpku.github.io/freqtrade-rattle/)**

Replay a moving-average strategy over 32 fictional closes. Compare account value before and after trading fees. Runs in your browser without registration, installation or API keys. [Open the interactive lab →](https://henryzhangpku.github.io/freqtrade-rattle/)

## Try an experiment

Set fees to zero to match both curves. Increase the fee and shorten the moving average to explore the cost of frequent switches. Copy a scenario link or download all 32 observations as CSV.

## Model and limits

Both accounts start with 100 units in cash. After the moving average is available, a close above it signals entry. Otherwise the strategy exits. The order fills at the following close. Each switch costs the selected basis points of account value. One basis point equals 0.01%. Open positions are marked to the final close. No slippage or taxes.

The [Rattle source and test](src/model.rt) use [Anthropic’s Rust dialect](https://github.com/anthropics/rattle/tree/main/rattle/tests/dialect). The build removes the dialect attribute and compiles with rustc to WebAssembly. Native Rattle compilation and formal verification have not been established.

## Rebuild

Install a current Rust toolchain, then run

```sh
rustup target add wasm32-unknown-unknown
./build.sh
```

This runs the model test and rebuilds docs/model.wasm. Serve docs/ over HTTP to preview locally. The first and second controls accept integer values from 2 to 10 and 0 to 150, respectively.

## Credits

[ freqtrade/freqtrade ](https://github.com/freqtrade/freqtrade) inspired the topic. [Anthropic’s Rattle](https://github.com/anthropics/rattle) provides the language design. This independent educational model is an original implementation of a small example. It does not reproduce the upstream platform, use its code or imply endorsement. Fictional data only. No trades or live models.

[Awesome Rattle Finance](https://github.com/henryzhangpku/awesome-rattle-finance) · [Browse all labs](https://henryzhangpku.github.io/awesome-rattle-finance/) · [Apache 2.0](LICENSE)
