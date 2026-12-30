# YaJarvis Radio 0.1.5 (101.ru)

This source fork adds 17 built-in 101.ru stations and Russian aliases. For a station with `api_channel`, the plugin requests the current `urlStream` from the 101.ru API immediately before starting playback. The request uses the same `YaJarvis-Radio/0.1` User-Agent as the stream player. No daemon, cron job, or token persistence is used.

## Build ARM64 package

The target device expects an ARM64 YaJarvis plugin package. Build on Linux/WSL with Rust stable, the `aarch64-unknown-linux-musl` target, Zig 0.15.2, and Python 3:

```sh
rustup target add aarch64-unknown-linux-musl
cargo install cargo-zigbuild --locked
cargo zigbuild --release --target aarch64-unknown-linux-musl
mkdir -p dist/arm64
cp target/aarch64-unknown-linux-musl/release/plugin dist/arm64/plugin
python3 - <<'PY'
import json
p=json.load(open('plugin.json',encoding='utf-8'))
p['arch']='arm64'
json.dump(p,open('dist/arm64/plugin.json','w',encoding='utf-8'),ensure_ascii=False,indent=2)
PY
(cd dist/arm64 && zip -r ../../jarvis-plugin-arm64.zip .)
```

Run tests first with `cargo test --locked`.
