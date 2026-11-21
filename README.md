# EQ Anatomy Lab（JUCE プラグイン）

by Johan Plus Kei — EQ の中身を「見て・聴いて・触って」学べる VST・AU 対応プラグイン（VST3 / AU / Standalone）

![EQ Anatomy Lab](docs/screenshot-main.png)

🔗 **学習ラボ・解説ページ / Learning labs & articles：** [Learning labs（GitHub Pages）](https://kazufumi01.github.io/) ・ [目次・解説記事（Seesaa・日本語）](https://jpk.seesaa.net/article/521891797.html)

## ⬇️ ダウンロード（ベータ版）/ Download (Beta)

**[最新版をダウンロード / Download latest](https://github.com/kazufumi01/EQAnatomyLab/releases/latest)** — 無料配布中 / Free download

| | 手動インストール（おすすめ） | インストーラー |
|---|---|---|
| **Mac**（macOS 11+, Apple Silicon / Intel） | [`EQAnatomyLab-0.1.0-mac.zip`](https://github.com/kazufumi01/EQAnatomyLab/releases/latest/download/EQAnatomyLab-0.1.0-mac.zip) | [`EQAnatomyLab-0.1.0-mac.pkg`](https://github.com/kazufumi01/EQAnatomyLab/releases/latest/download/EQAnatomyLab-0.1.0-mac.pkg) |
| **Windows**（10 / 11, 64bit）⚠️未検証 | [`EQAnatomyLab-0.1.0-win64.zip`](https://github.com/kazufumi01/EQAnatomyLab/releases/latest/download/EQAnatomyLab-0.1.0-win64.zip) | [`EQAnatomyLab-0.1.0-win64.exe`](https://github.com/kazufumi01/EQAnatomyLab/releases/latest/download/EQAnatomyLab-0.1.0-win64.exe) |

- インストール方法：**[INSTALL.md](INSTALL.md)**（日本語 / English）
- ⚠️ **Windows 版は実機での動作確認ができていません**（自動ビルドで作成。VST3 と Standalone）。 / The Windows build is untested on real hardware.
- Apple の公証・Windows のコード署名をしていないため、初回のみ警告が出ます。
- 不具合・要望は [Issues](https://github.com/kazufumi01/EQAnatomyLab/issues) へ。

---

## 主な機能

- **6 バンド EQ**：Bell / Shelf / Cut など。動作モードは Zero latency（ゼロレイテンシー）／Analog／Linear（リニアフェイズ）。位相はバンドごとに Min / Lin を選択
- **ダイナミック EQ**：バンドごとに DYN。検出ソースは In / SC / Mid / Side から選択
- **Mid/Side 処理**：バンドごとに St / M / S。SOLO M・S で「その成分だけ」を試聴（Side は左右に広がった音で確認）
- **Transient / Body 分離**：アタック部と胴鳴りを分けて EQ。スコープで検出の様子を見ながら Sens / Width / Attack を調整、検出専用の Low Cut と 2 バンド EQ、検出方式（Ratio / Slope）
- **周波数特性・位相・群遅延**を重ね描き／上下分割で同時表示。インパルス応答でプリリンギングを確認、Pre-ring solo
- **サチュレーター**（帯域指定・Tape など・オーバーサンプリング）、Auto gain、Delta（差分）試聴
- **A / B / C / D スロット**とモーフ
- **IN / OUT メーター**（ピーク・RMS）と **CORR（位相相関）メーター**
- **Ear Training（耳トレ）**と **22 本のレッスン**（Learn）。日本語 / English 切り替え

![Transient / Body スコープ](docs/screenshot-tb-scope.png)

---

## ビルド

```bash
./build.sh            # 手元の JUCE を使う（build.sh 内の JUCE_PATH を編集）
```

または JUCE 9.0.4 を自動取得：

```bash
cmake -B build -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release
cmake --build build --config Release -j
```

- 配布ビルドでは `-DEQA_COPY_AFTER_BUILD=OFF`（ビルド後のコピーを無効化）
- Mac のインストーラー作成：`packaging/mac/build_pkg.sh <version>` ／ `packaging/mac/build_zip.sh <version>`（出力は `dist/`）
- Windows は GitHub Actions（`.github/workflows/build-win.yml`、手動実行）で VST3 / Standalone をビルドし、Inno Setup でインストーラーを作成

## ライセンス

JUCE は **Starter ライセンス** で使用。配布物はフリーウェア使用許諾（`packaging/mac/resources/license.txt`）に従います。
ソースは学習目的で公開していますが、無断での再配布・販売はできません。

---

**Johan Plus Kei** — [Spotify](https://open.spotify.com/artist/30PV2gqUbDDwvuWtKaok0x) ・ [Apple Music](https://music.apple.com/us/artist/johan-plus-kei/519360150) ・ [X](https://x.com/johanpluskei) ・ [Instagram](https://www.instagram.com/johanpluskei) ・ [Learning labs](https://kazufumi01.github.io/)

---

**© 2026 Johan Plus Kei. All rights reserved.**
プラグイン・ソースコード・画像・文章の著作権その他の権利は Johan Plus Kei に帰属します。プラグインは無料で使えますが、ソースは学習のために公開しているもので、無断での転用・再配布・販売はできません。JUCE（Starter ライセンス）と VST3 SDK を使用しています。VST は Steinberg Media Technologies GmbH の登録商標です。
The copyright and all other rights in the plug-in, source code, images and text belong to Johan Plus Kei. The plug-in is free to use; the source is published for learning only and may not be reused, redistributed or sold without permission. Built with JUCE (Starter licence) and the VST3 SDK. VST is a registered trademark of Steinberg Media Technologies GmbH.
