<p align="center">
  <img src="media/banner.webp" alt="SapphireCraft — 261 モジュール、268 エフェクト、12 カテゴリ、約 1,500 プリセット、65 トランジション">
</p>

# SapphireCraft

**EffectCraft 向けのクリーンルーム開発、CPU のみで動作するシネマティックエフェクトスイート。**

261 モジュール · 268 エフェクト · 12 カテゴリ · 約 1,500 のプリセット · 65 トランジション

[**最新リリースをダウンロード**](https://github.com/justanshh/sapphirecraft/releases/latest) · [インストールガイド](INSTALL.md) · [全エフェクト](docs/effects.md) · [変更履歴](CHANGELOG.md)

言語: [English](README.md) · [简体中文](README.zh-CN.md) · [हिन्दी](README.hi.md) · [Español](README.es.md) · **日本語** · [العربية](README.ar.md)

---

SapphireCraft は、エディターが求めるシネマティックなルック（ブルーム、ライトレイ、オーロラ、グリント、フィルムダメージ、グレイン、ワイプなど）を、独立した WebAssembly モジュールとして EffectCraft に届けます。手持ちの CPU で動作し、1 ステップでインストールでき、各エフェクトには名前付きプリセットと完全に編集できる **Custom** モードがあります。

GPU 不要。スクリプト不要。外部アセット不要。Boris FX のコード、プリセット、アセットは含みません。

## 収録内容

| | |
| ---: | --- |
| **261** | モジュール |
| **268** | エフェクト（12 カテゴリ） |
| **約 1,500** | 名前付きプリセット |
| **65** | トランジション |
| **0** | GPU の必要数 |

- 各エフェクトは独立した `.wasm` モジュール（WebAssembly ABI 2）で、名前付きプリセットと全スライダーを備えます。
- 名前は `S_` で始まるため、スイート全体がエフェクトメニューでまとまります。
- エフェクトは **Custom** で追加されるため、最初の名前付きルックではなくニュートラルな既定値から始まります。
- 時間で変化するエフェクト（シェイク、フリッカー、フィルムダメージ、ライトスイープ）はタイムラインをスクラブするとアニメーションします。
- 控えめなメモリ使用と低解像度ステージにより、CPU でもプレビューが軽快です。

268 のうち 261 のエフェクトがこのビルドに含まれます。残り 7 つはホストのインポートを待つ時間系エフェクトです。[既知の制限](#既知の制限)をご覧ください。

## カテゴリ

| カテゴリ | エフェクト数 |
| --- | ---: |
| Adjust（調整） | 8 |
| Blur & Sharpen（ブラーとシャープ） | 19 |
| Color Correction（カラー補正） | 15 |
| Composite（合成） | 1 |
| Distort（歪み） | 38 |
| Generate（生成） | 27 |
| Keying（キーイング） | 4 |
| Light（ライト） | 25 |
| Render（レンダー） | 3 |
| Stylize（スタイル化） | 53 |
| Time（時間） | 10 |
| Transition（トランジション） | 65 |
| **合計** | **268** |

各エフェクトの説明は **[docs/effects.md](docs/effects.md)**（英語）をご覧ください。

## インストール

1. [Releases](https://github.com/justanshh/sapphirecraft/releases/latest) から **`SapphireCraft-1.4.3.zip`** をダウンロードします。
2. 解凍します。
3. EffectCraft で **Effect ▸ Install Effect Plug-in Bundle (Folder)…** を選びます。
4. `.wasm` ファイルが直接入っている **`Prism Suite Bundle`** フォルダーを選択します。

エフェクトはメニューに `S_…` として表示されます。アップグレード、アンインストール、トラブルシューティングは **[INSTALL.md](INSTALL.md)**（英語）をご覧ください。

## プリセットと Custom

各エフェクトには 5〜8 の名前付きルックと、すべてのコントロールを扱える **Custom** があります。

プリセットを選ぶとレンダー時にその値が適用されます。現在の EffectCraft ホストはプリセット選択時にスライダーを動かしません。これはホスト側の制限で、コントロールが欠けているわけではありません。コントロールをキーフレームするには **Custom** を使ってください。名前付きプリセットは、それが言及するコントロールを所有します。

## 動作環境

- **EffectCraft 0.26 以降**（WebAssembly ABI 2 対応）
- **CPU のみ** — GPU、CUDA、Metal は不要
- Windows で動作確認済み。モジュール自体は移植可能な WebAssembly です。

### 既知の制限

- 7 つの時間系エフェクトはホストの `ec.source_at` インポートが必要で、このビルドには含まれません: `S_FreezeFrame`、`S_TimeDisplace`、`S_TimeAverage`、`S_TimeSlice`、`S_TimeWarpRGB`、`S_Trails`、`S_TrailsDiffuse`。
- 2 つ目の画像入力（Z 深度、レイヤー合成、マットマッチング）や Mocha 形式のトラッキングが必要なエフェクトは含まれません。
- プリセットを選んでもスライダーはまだ動きません（ホスト側の制限）。
- これらは公開されている挙動の説明に基づくクリーンルームの近似実装であり、商用製品のコピーではありません。

## クリーンルームについて

SapphireCraft は独立した実装です。Boris FX / Sapphire のコード、プリセット、パラメーター値、アセット、サムネイル、逆コンパイルされたバイナリは含みません。公開された挙動の説明と独自のコードで構築されています。

**SapphireCraft は Boris FX と提携しておらず、承認や支援も受けていません。**

## フィードバック

[issue](https://github.com/justanshh/sapphirecraft/issues) に以下を添えて報告してください:

- EffectCraft のバージョンと OS、
- エフェクト名とプリセット（または Custom 設定）、
- 期待した結果と実際の結果、可能なら 1 フレームや短いクリップ。

## ライセンス

SapphireCraft は **フリーウェア** です。個人・商用を問わず無料でダウンロードして使えます。改造ビルドの販売、リブランド、再配布はできません。[LICENSE](LICENSE) を参照してください。

---

**Prism Studio** 製。
