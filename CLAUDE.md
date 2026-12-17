# CLAUDE.md

## キーボード構成

- キーボード: moNa2（トラックボール付き分割キーボード）
- コントローラー: XIAO nRF52840（`xiao_ble//zmk`）を左右に 1 つずつ
- 左手: ロータリーエンコーダー（`left_encoder` / EC11、a=D5・b=D0）
- 右手: トラックボール（PMW3610、MOTION=P0.02/D0）。右手がセントラルで、ZMK Studio も右側で有効（`build.yaml` 参照）
- ZMK 本体と各モジュールは cormoran の DYA 版（`config/west.yml`）
- シールド定義はリポジトリ直下の `boards/shields/mona2/`（`zephyr/module.yml` で読み込む）。キーマップは `config/mona2.keymap` が使われる（`boards/shields/mona2/mona2.keymap` は古いもので未使用）

## DYA Studio 対応

このファームウェアは DYA Studio（https://studio.dya.cormoran.works/）に対応している。次の項目は DYA Studio から実機に直接設定でき、**ビルドも書き込みも不要**:

- キーマップ（レイヤー・キー割り当て）
- コンボ
- マクロ
- トラックボール設定（CPI・速度・スクロール・軸反転・オートマウスレイヤーなど）
- エンコーダーの割り当て（runtime sensor rotate。keymap の `rsr_*` は初期値で、Studio で設定するとそちらが優先される）

これらの変更依頼には、まず DYA Studio での操作を案内し、`config/mona2.keymap` などのファイル編集は必要なときだけ行う。
Studio で保存した内容は keymap より優先されるので、keymap の初期値に戻したいときは Studio の「Restore Stock Settings」か `settings_reset` を使う。

## レイヤー

`WIN`(0) / `WIN_SUB`(1) / `MAC`(2) / `MAC_SUB`(3) / `IPAD`(4) / `IPAD_SUB`(5) / `SYMNUM`(6) / `FUNC`(7) / `WIRELESS`(8) / `WIN_JIS`(9) / `SYMNUM_JIS`(10)

- `WIN_JIS` は Win の上に重ねる差分レイヤー（OS のキーボード設定が日本語配列の Windows 用）。`WIRELESS` レイヤーの `&to WIN_JIS` で切り替える
- トラックボールは `MAC_SUB`(3) でスクロールになる（`config/mona2.keymap` 末尾の `&trackball_listener` の `scroller`）

## トラックボールの向き

- センサーの軸反転は `config/mona2_r.conf` の `CONFIG_PMW3610_INVERT_X` / `CONFIG_PMW3610_INVERT_Y`（cormoran ドライバは DT の `invert-x` などに対応していない）
- さらに `mona2_r.overlay` の listener で Y を反転してから runtime input processor に渡している（旧設定と同じ向き）
- COROPIT 版などで向きが合わないときは、まず DYA Studio の Trackball タブで反転を切り替える

## Physical layout（`boards/shields/mona2/mona2.dtsi`）

- 座標は 1 キー = 100、左上が原点（x は右、y は下に増える）
- `physical_layout0` のキー配列（42 キー）のほか、DYA Studio 表示用に `trackball0` と `encoder0` の位置（`x` / `y` / `size`、x / y は外接正方形の左上）を持つ

## ビルドと書き込み

- ビルドは GitHub Actions（`.github/workflows/build.yml`、マトリクスは `build.yaml`）。push すると自動で走る
- push 後は `gh run watch` で結果を確認する
- `config/mona2.keymap` を push すると `Draw ZMK Keymap` workflow が `keymap-drawer/` を更新するコミットを積むので、次の push の前に `git pull` する
- dtsi（physical layout など）を変えたときは、ビルドしてできた左右両方のファームウェア（`mona2-left-xiao_ble` と `mona2-right-xiao_ble`）を書き込む
- ZMK のバージョンを大きく変えたときやペアリングがおかしいときは、左右に `settings-reset-xiao_ble` を書き込んでから通常のファームウェアを書き直し、PC 側のペアリングもやり直す
