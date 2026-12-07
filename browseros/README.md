# BrowserOS のための変更（Progate/photocraft の browseros）

storytold/photocraft の上に、BrowserOS の Rust の target（`wasm32-browseros-linux-musl`）で組むための変更を足したブランチ。
使う側は Progate/packages の `packages/browser-photoshop/native/Cargo.toml` で、このブランチのコミットを rev で指す。

## 変更

### `cfg(target_arch = "wasm32")` はブラウザーの wasm を指す

上流は wasm32 をすべてブラウザーとして扱い、wasm-bindgen・web-sys の経路を選ぶ。BrowserOS は wasm32 だが、スレッド・
ファイル・時計が Linux の syscall で動くので、Linux と同じネイティブの経路を通す。`.rs` と `Cargo.toml` の
`target_arch = "wasm32"` を `all(target_arch = "wasm32", target_os = "unknown")` に変える。変換は手で直さず
`browseros/narrow-wasm-cfg.py` でかける（Progate/craft-libs の browseros-* と同じスクリプト）。

ただし更新の確かめ（`crates/ui-egui/src/updates_ui.rs`）は変換から外し、ブラウザー版と同じ道を通す。配った版を自分で
入れ替えるデスクトップの仕組みで、BrowserOS ではアプリをパッケージで配るため。

### craft-libs は Progate/craft-libs の `browseros-photocraft`

craft-libs の依存を、同じ変換をかけた Progate/craft-libs の `browseros-photocraft` のコミットへ向ける。

### `crates/ui-egui` の窓まわり

BrowserOS では窓をホスト（packages の browser-egui）が持ち、eframe の `Frame` は native の窓も wgpu の描画状態も持たない。

- `Cargo.toml`: eframe の wgpu の既定のバックエンド（Vulkan など）は BrowserOS では組まない（`target_vendor = "browseros"` 以外で `wgpu`）。
  ファイルの窓の親に使う raw-window-handle を BrowserOS に足す
- `app.rs`: `embed::before_ui(…, frame)`（native の窓をランタイムに渡す）は wasm32 では呼ばない
- `app/gpu.rs`: `available_adapters` は native だけ
- `file_dialog.rs`: BrowserOS ではファイルの窓に親の窓を渡さない（`NoParentWindow`）
- `monitor_status.rs`: 画面の色の設定を読む `poll_frame` は native の Linux だけ

## 上流に合わせて上げるとき

storytold の新しいコミットをこのブランチに merge し（rebase しない）、コンフリクトは上流の側を取ってから
`python3 browseros/narrow-wasm-cfg.py` をかけ直して commit する。craft-libs の rev が変わったら、Progate/craft-libs の
`browseros-photocraft` も同じ手順で上げてから Cargo.toml の rev を揃える。
