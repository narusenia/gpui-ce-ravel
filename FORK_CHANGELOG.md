# Ravel Fork Changelog (`gpui-ce-ravel`)

Ravel 向けのフォーク差分を新しい順に記録する。上流への追従・rebase や Ravel 側のピン rev 更新時にこのファイルへ追記する。

## 2026-12-25 (`fix/ravel-macos-escape-window-close-and-wgpu-size`)

- **`gpui_macos`**:
  - `handle_key_event` で IME 変換中（`is_composing`）でない素の Escape を `[inputContext handleEvent:]` が `doCommandBySelector:` を呼ばず `YES` で握り潰す経路を修正し、`run_callback` 経由で GPUI のキーイベント・ショートカット・`observe_keystrokes` へ届くようにした（`MED-APP-43`）。
- **`gpui`**:
  - `Window` に削除フラグ（`WindowRemovedGuard`）を持たせ、`remove_window()` / `on_close` / `Drop` 後に届くプラットフォームコールバック（`on_resize`・`on_moved`・`on_appearance_changed` の遅延タスク・`on_request_frame` 等）が `handle.update(...).log_err()` で `ERROR gpui::window: window not found` を吐かないようにした（`LOW-APP-23`）。
- **`gpui_windows` / `gpui_wgpu`**:
  - `CreateWindowExW` が `WM_NCCREATE` へ渡す `CW_USEDEFAULT`（`-2^31`）を `WindowsWindowState::new` で 0 に正規化し、`WgpuRenderer::{new,update_drawable_size}` も `DevicePixels` の負値を 0 にクランプして初回サーフェスサイズ `2^31` 要求と `16384x16384` クランプ警告を解消した（`LOW-UI-04`）。

## 2026-12 (`417a30bb`)

- `gpui-ce` 0.2.2 ベース、wgpu 29 / Windows DX12 共有デバイス・デバッグ bounds 公開・macOS `NSNotFound` センチネル修正。
