---
marp: true
theme: my-slideshow-theme
paginate: false
style: |
  .note { font-size: 20px; font-weight: 600; color: var(--color-muted); }
  table { font-size: 26px; }
  .bigdiff pre { font-size: 40px; }
  .quote2 p { display: flex; gap: 16px; margin: 0; }
  .quote2 img { width: 540px; border: 1px solid #ccc; }
  td:first-child, th:first-child { white-space: nowrap; }
  .safety td:nth-child(2) { white-space: nowrap; }
  .safety table { font-size: 24px; }
  .safety td, .safety th { white-space: nowrap; }
  .sum { font-size: 40px; line-height: 1.7; text-align: center; }
  .sum code { font-size: 34px; }
  .big { font-size: 64px; font-weight: 800; color: var(--color-accent); text-align: center; margin: 12px 0; }
  /* マスコットを本文の右に置く。上端揃えにして帽子が枠で切れないようにする */
  .with-mago { display: grid; grid-template-columns: 1fr 260px; gap: 8px 24px; align-items: start; }
  .with-mago ul { margin: 0; }
  .with-mago p { margin: 0; }
  .with-mago img { width: 260px; height: auto; margin: 0 auto; }
  /* 公式ベンチマークの表（スクリーンショット） */
  .bench p { margin: 4px 0 12px; }
  .bench img { width: 960px; margin: 0 auto; }
  /* 関西の宣伝：チケット販売ページの QR と URL */
  .qr { display: flex; justify-content: center; margin-top: 8px; }
  .qr figure { margin: 0; text-align: center; font-size: 24px; line-height: 1.4; }
  .qr .label { font-size: 28px; font-weight: 700; color: var(--color-accent); margin-bottom: 8px; }
  .qr img { width: 280px; height: 280px; margin: 0 auto; }
  .qr .url { margin-top: 12px; font-size: 26px; font-weight: 600; }
---

<!-- _class: title -->

# PHP のプロダクトに mago を入れてみた<br>〜入れてよかったものと、見送ったもの〜

2026/12/08 PHPerKaigi mini #7

おさない

<!--
〜0:10 「自分たちのプロダクトに mago を入れてみた話をします」
-->
---

# この LT の目的

- Laravel のプロダクトに mago を入れて試した結果を共有すること
- 「ちょっと触ってみようかな」と思ってもらうこと

<!--
〜0:20 導入をすすめる話ではなく「試してみた報告」だと最初に言う。
-->

---

# mago とは

<div class="with-mago">

<div>

- Rust のエコシステムに着想を得た、PHP 向けの包括的なツールチェーン
  - https://mago.carthage.software/latest/en/
  - https://github.com/carthage-software/mago

</div>

![mago](./images/mago.png)

</div>

<!--
〜0:30 「PHP 向けの、Rust で書かれた統合ツール」と一言で。
-->

---

# mago に組み込まれている機能

| コマンド | 役割 | 近いツール |
|---|---|---|
| `mago format` | フォーマッター | PHP-CS-Fixer / Pint |
| `mago lint` | リンター | PHPMD / PHP_CodeSniffer |
| `mago analyze` | 静的解析 | PHPStan / Psalm |
| `mago guard` | アーキテクチャテスト | Deptrac / PHPArkitect |

<!--
〜0:45 表を上から読む。「近いツール」は置き換えられるという意味ではなく、同じ領域という意味で言う（公式が「同じ領域」と明言しているのは guard の Deptrac・PHPArkitect。ほかは目安）。
-->

---

# mago の特徴

- Rust 製で速い：WordPress で計測した公式ベンチマーク

<div class="bench">

![mago 公式サイトのベンチマーク](./images/mago-benchmarks.png)

</div>

- 各ツールの設定を `mago.toml` 1つのファイルに書ける
- 公式 README は「exceptional developer experience」をうたっている

<span class="note">出典: https://mago.carthage.software/ （ベンチマークは 2026-12-06 更新の値）</span>

<!--
〜1:00 表の右端「×」は、一番遅い比較対象が mago の何倍かかるか。「静的解析で134倍、lint で188倍、format で126倍」と右端だけ読む。WordPress での公式の計測で、うちのプロダクトの数字ではない（うちの数字は8枚目で出す）。設定ファイルも mago.toml 1つ。
-->

---

# プロダクトに入れるきっかけ

<div class="quote2">

![松尾さんの発表 表紙](./images/matsuo-01.jpg)
![松尾さんの発表 21枚目](./images/matsuo-21.jpg)

</div>

- PdM が PHPカンファレンス香川2026 で松尾篤さんの発表を聴講
- **速さ** に注目して「入れてみたい」→ 自分が導入・検証を担当

<span class="note">引用: https://speakerdeck.com/matsuo_atsushi/phpconkagawa-static-analysis-tools-for-long-lived-codebases-202605</span>

<!--
〜1:20 左は松尾さんの発表の表紙、右は mago を紹介した章の扉（21枚目）。「120万行超を試しに解析して約30秒」は画面に無いので、松尾さんの発表の数字として口頭で言う。「全面移行はせず検証中」という温度感がうちと同じ。発表を聞いて注目したのは PdM で、決め手は速さ。導入と検証は自分がやった。
-->
---

# 導入・検証したもの

Laravel 製の API（比較的小さめのコードベース）

| | before | after |
|---|---|---|
| format | PHP-CS-Fixer | **mago format** |
| lint | なし | **mago lint** |
| 静的解析 | PHPStan＋Larastan | PHPStan＋Larastan（analyze は見送り） |
| アーキテクチャ | Deptrac | PHPArkitect（guard と比較・検証中） |

<!--
〜1:40 整形は PHP-CS-Fixer を手で回していた、とだけ言う。CI に入っていなかった理由（遅かったから等）にはつなげない（整形のチェックをもともと CI に入れていなかっただけ）。アーキテクチャテストの Deptrac → PHPArkitect は mago とは別の流れ。
-->

---

# 測定結果

| ツール | 所要時間 |
|---|---|
| PHP-CS-Fixer（導入前の設定・1コア） | 約16.8秒 |
| `mago format --check` | **約0.1秒** |
| `mago lint` | **約0.1秒** |

- CI でも mago のジョブは約14秒、**本体は約1秒**

<span class="note">※ルール、対象ファイル数は一致しないため、単純比較ではない</span>

<!--
〜2:05 山場の1つ目。速さの事実だけ言う。「速いから CI に入れられた」とは言わない（整形のチェックはもともと CI に無かっただけで、速さが理由ではない）。ルールが完全一致しないことは必ず言う。
-->

---

# format を移したら：PHP-CS-Fixer と同じにならない

既存の設定に一番近い `psr-12` プリセットを選んでも、整形結果が変わる

<div class="bigdiff">

```diff
- declare(strict_types=1);
+ declare(strict_types = 1);
```

</div>

- formatter を当てたら 650 ファイルに declare の差分

<!--
〜2:25 declare の差分だけ見せる。650 は「整形と自動修正を一括で当てたコミット（698 ファイル）」の中の数字。「format だけで 698」とは言わない。バグだったことはここではまだ言わない（11枚目のオチ）。末尾カンマや改行など、ほかの差分には触れない（PSR-12 との関係が説明しにくく、不正確になりやすいため）。
-->

---

# どう乗り越えたか：規約をツールに合わせた

- 二択：ツールを規約に寄せる ／ **規約をツールに合わせる** ← こちら
- mago の formatter は「opinionated by design」（公式）
  - 元の書式を捨てて出し直す
- できた理由：コードベースが小さめ・リファクタリングのフェーズだった

<!--
〜2:45 二択を読んでから、後者を選んだと言う。整形だけのコミットに分けたことも口頭で添える。大きなプロダクトの名前は出さない。「設定ができなかったから」とは言わない。
-->

---

# 実は… declare の空白はバグだった

```diff
- declare(strict_types=1);    // PSR-12 が決めている形
+ declare(strict_types = 1);  // mago 1.42 の psr-12 プリセット
```

- PSR-12：declare は **スペースなし** で `declare(strict_types=1)`
- psr-12 プリセットの設定が **真反対** になっていた
- 導入の約3か月後、**1.51.1 で修正**（mago の issue #2416）

<span class="note">出典: https://github.com/carthage-software/mago/issues/2416</span>

<!--
〜3:00 オチ。「規約をツールに合わせたら、合わせた先がバグだった」。笑いを待たずに次へ。ほかの差分が PSR-12 に合っているかには触れない。
-->

---

# lint を入れたら：既存コードに千件規模の指摘

- lint 専用のツールが無かったところに `mago lint` を入れた
- 既存のコードに **千件規模** の指摘

<!--
〜3:15 「mago で困った」ではなく「見えていなかったものが見えた」という効能として言う。件数の内訳は言わない（「千件規模」まで）。
-->

---

# mago lint の自動修正には安全度がある

<div class="safety">

| 安全度 | どんな修正か | 例 |
|---|---|---|
| **safe** | 意味を変えない | `$this` を使わないクロージャを `static` に<br>使っていない `use` を消す |
| potentially-unsafe | 意味が少し変わりうる | `declare(strict_types=1);` を足す<br>`in_array()` に `strict: true` を足す |
| unsafe | ロジックが大きく変わりうる | 中身が空のループを消す<br>（ループの条件にある関数呼び出しも消える） |

</div>

※そもそも自動修正が付いていない指摘もある

<span class="note">出典: mago 公式ドキュメント「Reporting and fixing options」／ mago 1.65.1 のソース</span>

<!--
〜3:30 表は「下に行くほど意味が変わるリスクが大きい」を言う。safe の例（static クロージャ・使っていない use）は導入時に実際に一括で直ったもの。potentially-unsafe の例のうち strict_types は実際に baseline に入ったもの。in_array の `strict: true` は strict-behavior ルールの修正の例（mago は名前付き引数で足す）。unsafe の例（no-empty-loop）はうちのコードには無く、mago のルールから持ってきた例なので「たとえば」と言う。最後に「安全度とは別に、そもそも自動修正が付いていない指摘もある」と分けて言う。自動修正なしを安全度の一番下（いちばん危ない）のように言わない。件数は言わず「半分ほどに自動修正が付いていた」と濁す。
-->

---

# 対応方針

1. safe は `mago lint --fix` で一括適用
2. potentially-unsafe と自動修正なしは baseline に退避
   - 今ある指摘を記録し、新しく増えた指摘だけを違反にする
3. baseline はリスクの低い順にリファクタリング

<!--
〜3:45 baseline の件数（導入時・現在とも）は出さない。baseline に入れたのは自動修正なし（名前付き引数、空チェック、引数が多すぎる など）と potentially-unsafe（strict_types の追加、テストのアサーションの書き方 など）。unsafe に当たる指摘は無かったので「unsafe を baseline に入れた」とは言わない。「リスクの低い順」はチームで独自に付けた段階（構文の機械的な置換 → 意味が変わりうる → 設計の変更）で、mago の安全度とは別。混ぜて言わない。
-->

---

# analyze は見送った

- PHPStan ではほぼ指摘のないコードに **数千件規模** の指摘
  - ほとんどが誤検知
- 原因：**公式の Larastan 相当が無い**
  - Eloquent のマジックプロパティ・Pest の `$this` を理解できない
- 別の話として、PHPStan の拡張（strict-rules など）も読み込めない

→ 型チェックは **PHPStan＋Larastan のまま**

<!--
〜4:05 具体的な件数は言わない。strict-rules は誤検知の原因ではなく「同じだけの検査が足りない」側の話なので、原因とは分けて言う。「使えない」ではなく「Laravel には今はまだ合わなかった」。第三者の laramago はあるが、扱える範囲は一部なので「公式の」と付ける。
-->

---

# 今後の展望

- アーキテクチャテスト：PHPArkitect → `mago guard` を検証中
  - 検証では **約3秒 → 約0.05秒**
- **ワーカー（拡張）**：PHP で書いた独自ルールを mago から呼ぶ
  - mago が PHP のワーカーを別プロセスで起動する仕組み
  - guard で書けないルールを補えるか試作中

<!--
〜4:20 2つとも「検証中・試作中」。置き換えが決まったとは言わない。guard の数字は「検証では」を付ける。押していたら見出し2つだけ読んで流す。
-->

---

# まとめ

- format と lint は **速くて、入れてよかった**
- analyze は Laravel では **まだ様子見**
- まずは手元で一度 `mago format --check`

<!--
〜4:30
-->

---

<!-- _class: profile -->

# 自己紹介

![profile](./images/my-sns-icon.jpg)

<div class="profile-body">

<p class="profile-name">おさない</p>

<p class="profile-handle">X: @000sak000</p>

- PHPカンファレンス新潟2026 コアスタッフ

</div>

<!--
〜4:35 自己紹介はこの枚だけ。「おさないです。X は @000sak000。新潟2026のコアスタッフもやっています。mago 触ってる方、ぜひ話しかけてください」
-->

---

<!-- _class: promo -->

# PHPカンファレンス関西2026

- 日時：2027/1/16(土)
- 会場：京都リサーチパーク 4号館（JR丹波口駅から徒歩5分）

![PHPカンファレンス関西2026](./images/kansai-2026-ogp.png)

https://2026.kphpug.jp/

<!--
〜4:43 名前は「2026」だが開催は2027年1月。
-->

---

# チケット販売中

<div class="qr">
  <figure>
    <div class="label">チケット販売ページ</div>
    <img src="./images/kansai-ticket-qr.png" alt="チケット販売ページのQRコード">
    <div class="url">https://phpcon-kansai-2026.peatix.com/</div>
  </figure>
</div>

<!--
〜4:50 「チケット販売中です。QR から買えます。ありがとうございました」。当日スタッフの募集は終わっているので触れない。
-->
