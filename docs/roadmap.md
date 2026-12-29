# 進め方

作り込む前に、見る人と見本を決めます。この順番と時間の上限で始めることは、リポジトリの持ち主が[決めました](https://github.com/sa-kei728/reelweave-core/blob/main/docs/decisions/D-2.md)。上限は、手作りの見本を作った後に見直します。

今は、手順5の見本に使うものをそろえています。

1. **済み:** リポジトリを一度に作り、要求の粗案を置く。
2. **済み:** 要求の粗案を通しで見直し、渡すデータと受け取るデータが合うかを確かめる。上限は2時間。結果は[データの形](https://github.com/sa-kei728/reelweave-core/blob/main/docs/data.md)。
3. **済み:** 題材を1つ選び、企画書を1ページ書く。8項目が埋まり、リポジトリの持ち主が自分の言葉で認めたら終わり。上限は2時間。結果は[DDRの企画書](https://github.com/sa-kei728/reelweave-research/blob/main/plans/ddr.md)。
4. **一部済み:** 良い例を2〜3本、悪い例を1本分解し、ノウハウ集に10件書く。上限は3時間。[ノウハウ10件](https://github.com/sa-kei728/reelweave-research/blob/main/knowledge/short-video-non-players.md)は書けた。[動画の分解](https://github.com/sa-kei728/reelweave-research/issues/6)は残っているが、急がず、手順5と並べて進める。
5. **次:** 手作りの見本を1本作る。60〜90秒。面倒だった作業も記録する。上限は3時間。始める前にそろえるものは、[見本のissue](https://github.com/sa-kei728/reelweave/issues/4)の確認表にある。
6. 見本を見て決める。人に見せたいと思えたら進む。思えなければ3に戻るか、終わりにする。1日以上置いてから、リポジトリの持ち主が見直して決める([決定](decisions/D-4.md))。
7. 機能を1つだけ作り、手作りの見本と同じ質になるかを比べる。
8. もう1つの題材の短い録画で試す。
9. 2つ目の機能とつなぎ、受け渡すデータの形を固める。

コードは、6で進むと決めるまで作りません。声の聞き比べは、録画も企画も要らないので、5と並べて進められます。

## リポジトリの持ち主が決めること

決まったこと:

- **最初の題材:** DDR。見る人は、DDRを遊ばない人([決定](https://github.com/sa-kei728/reelweave-research/blob/main/docs/decisions/D-2.md))。
- **曲の切り方:** DDRでは、曲を途中で切ってよい(同じ決定)。
- **公開とライセンス:** 11個ともライセンスなしで公開し、後で付ける([決定](decisions/0001-repositories.md))。
- **見本の確かめ方と、使うソフト:** 持ち主が見直して決める。無料の編集ソフトと合成音声を使う([決定](decisions/D-4.md))。

まだ決まっていないこと:

- 見本に使う録画([見本のissue](https://github.com/sa-kei728/reelweave/issues/4))。
- どのライセンスを、いつ付けるか。
