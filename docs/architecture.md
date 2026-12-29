# 全体アーキテクチャ

題材ごとの部品だけを差し替えれば、ほかの機能をそのまま使える形にします。

受け渡すデータの粗い形と、つなぎ方は、リポジトリの持ち主が[決めました](https://github.com/sa-kei728/reelweave-core/blob/main/docs/decisions/D-2.md)。機能の分け方と、題材ごとの部品の表は、まだ粗案です。

```mermaid
flowchart TD
  core["core<br>素材の読み込み"] --> footage(["素材の一覧"])
  footage --> signals["signals<br>手がかりの解析"]
  footage --> parts["ddr / pokemon<br>題材ごとの部品"]
  footage --> cut["cut<br>切り抜き"]
  footage --> screen["screen<br>画面づくりと合成"]
  signals --> clues(["手がかり"])
  clues -->|読む| parts
  parts -->|足す| clues
  clues --> structure["reelweave<br>構成"]
  clues --> cut
  clues --> script["script<br>台本作成"]
  clues --> screen
  research["research<br>調査、ノウハウ集"] -->|企画書| structure
  core -->|確かめた結果| structure
  structure -->|構成| cut
  structure -->|構成| script
  parts -->|切り方の指定| cut
  parts -->|用語と読み| script
  parts -->|用語と読み| voice["voice<br>声の調整"]
  parts -->|隠さない範囲| screen
  cut -->|切り抜き案| script
  cut -->|切り抜き案| screen
  script -->|台本| voice
  script -->|台本| screen
  voice -->|音声| screen
  screen -->|合成した映像| encode["encode<br>エンコード"]
  screen -->|編集タイムライン| other["ほかの編集ツール"]
```

四角は機能、角の丸い枠は、いくつもの機能が使うデータです。矢印はデータの流れで、横の文字が渡すデータの名前です。人が書いて渡すもの(録画、目標の長さ、メモなど)と、人だけが受け取るもの(字幕のファイル、公開用の動画など)は、図に入れていません。

- **題材の部品は、手がかりを読んで、手がかりを足します。** 使う側は、共通の解析と題材の部品のどちらが見つけたかを、気にせずに読めます。
- **正しいのは、coreの[データの形](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md)です。** 作る機能と使う機能が、この図と食い違ったら、図を直します。

## 機能の分け方

「片方だけ使いたいか」と「良し悪しを別々に確かめられるか」で分けます。

- **解析と切り抜きを分ける:** 解析の結果は、台本、効果、配置でも使います。
- **効果と配置をまとめる:** 拡大や大きい文字は場所を取るので、別々に決めると重なります。
- **合成を画面づくりに入れる:** 配置を決めるだけでは映像にならず、単独で使えません。
- **声を画面づくりより先に作る:** 声の長さが決まらないと、字幕と効果の時刻が決まりません。

## 共通の部分と、題材ごとの部分

DDRとポケモンの両方でそのまま使えるなら共通の機能に、使えないなら題材ごとの部品に置きます。ポケモンの列は想定で、録画では確かめていません。

| 機能 | DDRの部品 | ポケモンの部品 |
|---|---|---|
| 手がかりの解析 | 曲の区間、拍、結果の画面 | ターンの区切り、ひんし、残りHP、勝敗 |
| 構成 | ランクや自己ベストの重さ | 逆転や読み合いの重さ |
| 切り抜き | 曲は途中で切ってよい([決定](https://github.com/sa-kei728/reelweave-research/blob/main/docs/decisions/D-2.md))。拍に合わせるかは、まだ決めていない | 技を選ぶ待ち時間を飛ばすか |
| 台本作成 | 譜面と判定の用語 | ポケモン、技、持ち物の用語 |
| 声の調整 | 曲名の読み | ポケモンと技の名前の読み |
| 画面づくり | 矢印と判定を隠さない | HPと技の欄を隠さない |

## つなぎ方

- 基本は、Gitのタグを指定したパッケージインストールで使います。
- Python以外のツールから使うときや、ソースごと固定したいときは、submoduleで使います。
- 機能が頼ってよいのは`reelweave-core`だけです。
