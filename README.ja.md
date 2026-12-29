# reelweave

[English](README.md)

録画から、見たくなる動画を作るための道具をまとめたプロジェクトです。機能ごとにリポジトリを分け、単独でも、組み合わせても使えるようにします。

> 要求を粗く固めている段階です。コードはまだありません。

このリポジトリには、全体アーキテクチャ、決定の記録、使うバージョンの組み合わせを置きます。機能を順に呼び出して1本の動画にする部分も、ここに作ります。

- [全体アーキテクチャ](docs/architecture.md)
- [進め方](docs/roadmap.md)
- [決定の記録](docs/decisions/0001-repositories.md)

## リポジトリの一覧

| リポジトリ | 役割 | 作り方 |
|---|---|---|
| reelweave | 全体アーキテクチャ、構成、つなぐ部分 | 自作 |
| [reelweave-core](https://github.com/sa-kei728/reelweave-core) | 共通の土台 | 一部はFFmpegのWrapper |
| [reelweave-signals](https://github.com/sa-kei728/reelweave-signals) | 手がかりの解析 | 自作。文字起こしは既にあるツールのWrapper |
| [reelweave-cut](https://github.com/sa-kei728/reelweave-cut) | 切り抜き | 自作 |
| [reelweave-script](https://github.com/sa-kei728/reelweave-script) | 台本作成 | Claude CodeのWrapper |
| [reelweave-voice](https://github.com/sa-kei728/reelweave-voice) | 声の調整 | VOICEVOXのWrapper |
| [reelweave-screen](https://github.com/sa-kei728/reelweave-screen) | 画面づくりと合成 | 配置と効果は自作。合成はFFmpegのWrapper |
| [reelweave-encode](https://github.com/sa-kei728/reelweave-encode) | エンコード | FFmpegのWrapper |
| [reelweave-ddr](https://github.com/sa-kei728/reelweave-ddr) | DDRの部品 | 自作 |
| [reelweave-pokemon](https://github.com/sa-kei728/reelweave-pokemon) | ポケモンの部品 | 自作 |
| [reelweave-research](https://github.com/sa-kei728/reelweave-research) | 調査、ノウハウ集、企画書 | 文書が中心 |

## 受け渡すデータ

構成は、このリポジトリで作ります。

- **受け取るもの:** 手がかり、企画書、確かめた結果
- **渡すもの:** 構成(場面の順番、役割、伝えること、根拠)

すべての機能の間で受け渡すデータは、reelweave-coreの[データの形](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md)にあります。

## このリポジトリの必須の要求(粗案)

1. 見せる場面の順番と役割(構成)を決め、人が直せる。
2. 機能を順に呼び出し、途中のデータを残す。
3. 動くことを確かめた、機能のバージョンの組み合わせを記録する。

構成の決め方は、まだ決めません。企画書と手作りの見本を見てから決めます。DDRとポケモンで同じ決め方になったら、別の機能として分けます。

## 開発

```sh
python3 scripts/check_docs.py
```

コーディングエージェントへの指示は [AGENTS.md](AGENTS.md)(英語)にあります。

## ドキュメント

- [開発ツール](docs/ja/tools.md)
- [エージェントハーネス](docs/ja/harness.md)
- [開発と保守のルール](docs/ja/rules.md)
- [脆弱性の報告](SECURITY.md)

## ライセンスと権利

ライセンスはまだ決めていません。内容を読むことはできますが、再利用は許諾していません。

DanceDanceRevolutionとBEMANIの名前、ゲーム、楽曲、画像の権利は、コナミデジタルエンタテインメントなど、それぞれの権利者にあります。ポケモンの名前、ゲーム、楽曲、画像の権利は、それぞれの権利者にあります。録画、楽曲、ゲームの画像は、このリポジトリに入れません。

ここに書いたほかの製品やサービスの名前と権利は、それぞれの権利者にあります。このプロジェクトは非公式で、どの権利者とも関係がありません。
