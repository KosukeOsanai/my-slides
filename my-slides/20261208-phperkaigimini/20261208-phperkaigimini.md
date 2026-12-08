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
  /* 公式サイトの機能紹介（スクリーンショット） */
  .features p { margin: 4px 0; }
  .features img { width: 720px; margin: 0 auto; }
  /* PHPerシール：説明を左、シールの例を右に置く */
  .sticker { display: grid; grid-template-columns: 1fr 360px; gap: 8px 32px; align-items: start; }
  .sticker ul, .sticker ol, .sticker p { margin: 0; }
  .sticker img { width: 360px; height: auto; }
  .sticker .caption { font-size: 20px; color: var(--color-muted); text-align: center; margin-top: 4px; }
  /* 関西の宣伝：チケット販売ページの QR と URL */
  .qr { display: flex; justify-content: center; margin-top: 8px; }
  .qr figure { margin: 0; text-align: center; font-size: 24px; line-height: 1.4; }
  .qr .label { font-size: 28px; font-weight: 700; color: var(--color-accent); margin-bottom: 8px; }
  .qr img { width: 280px; height: 280px; margin: 0 auto; }
  .qr .url { margin-top: 12px; font-size: 26px; font-weight: 600; }
---

<!-- _class: title -->

# Laravel のプロダクトを mago にどこまで寄せられるか<br>〜寄せたもの、見送ったもの、これから〜

2026/12/08 PHPerKaigi mini #7

おさない

<!--
〜0:10 「自分たちのプロダクトのツールを、mago にどこまで寄せられるか試した話をします」
-->
---

# このLTの目的

- magoの導入を考えている人に、プロダクトで導入・検証した事例を紹介すること
  - 各機能のうち、どれを採用したか
  - 置き換えた箇所はどれだけ効果があったか

<!--
〜0:20 「すすめる話ではなく、1つの事例。自分のプロダクトと比べる材料にしてほしい」と言う。最初から「全部 mago に寄せる」つもりだったとは言わない（導入時は format・lint だけで、analyze は対象外だった。寄せられるかは入れたあとに出てきた問い）。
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

<span class="note">※ほかに `mago guard`（アーキテクチャテスト）もある</span>

<div class="features">

![mago 公式サイトの機能紹介（analyze・lint・format）](./images/mago-features.png)

</div>

<span class="note">出典: https://mago.carthage.software/</span>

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

- PdMがPHPカンファレンス香川2026で松尾さんの発表を聴講
- ツールを速くして、開発者体験を良くすることが目的

<span class="note">引用: https://speakerdeck.com/matsuo_atsushi/phpconkagawa-static-analysis-tools-for-long-lived-codebases-202605</span>

<!--
〜1:20 左は松尾さんの発表の表紙、右は mago を紹介した章の扉（21枚目）。「120万行超を試しに解析して約30秒」は画面に無いので、松尾さんの発表の数字として口頭で言う。「全面移行はせず検証中」という温度感がうちと同じ。発表を聞いて注目したのは PdM で、決め手は速さ。導入と検証は自分がやった。
-->
---

# 前提条件

- Laravel製のAPI、プロダクト内だと比較的小規模なコードベース
- リファクタリングの一環として

| | before | after |
|---|---|---|
| format | PHP-CS-Fixer | mago format |
| lint | なし | mago lint |
| analyze| PHPStan＋Larastan | PHPStan＋Larastan（analyze は見送り） |

<!--
〜1:40 「この条件を覚えておいてください。結果はこの条件で決まりました」と言う。条件（小さめ・リファクタリング中・lint なし・PHPStan＋Larastan）は、あとの章で判断の理由として出てくる。整形は PHP-CS-Fixer を手で回していた、とだけ言う。CI に入っていなかった理由（遅かったから等）にはつなげない（整形のチェックをもともと CI に入れていなかっただけ）。アーキテクチャテストのツール名（Deptrac → PHPArkitect の移行）は言わない（mago とは別の流れで、事例の条件には関係しない）。
-->

---

# 速度は向上したか

| ツール | 所要時間 |
|---|---|
| PHP-CS-Fixer（導入前の設定・1コア） | 約16.8秒 |
| `mago format --check` | 約0.1秒 |
| `mago lint` | 約0.1秒 |

- PR毎に回しても、magoのジョブは約14秒（本体は format・lint とも1秒前後）

<span class="note">※ルールと対象ファイルは完全には一致しない</span>

<!--
〜2:05 山場の1つ目。速さの事実だけ言う。「速いから CI に入れられた」「CI が速くなった」とは言わない（整形のチェックはもともと CI に無かっただけで、mago のジョブは新しく足したもの）。CI の「本体は format・lint とも1秒前後」は、残りは checkout などの準備だと添える。ルールが完全一致しないことは必ず言う。
-->

---

# mago format の対応

- 既存の設定に一番近い `psr-12` プリセットを選んでも、PHP-CS-Fixer と同じ整形にならない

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

# mago format の対応

- 規約をツールに合わせる方針で対応
  - `declare(strict_types = 1)` も含め、magoが出力した形式を全て受け入れた
- できた理由：コードベースが小さかった、リファクタリングのフェーズだった
  - 大きいコードベースなら、同じ判断はしにくい

<!--
〜2:45 「規約をツールに合わせる方針にした。declare のスペースも含めて、mago が出した形を全部受け入れた」と言う。できた理由は「小さいコードベース・リファクタリング中」。整形だけのコミットに分けたことも口頭で添える。大きなプロダクトの名前は出さない。「設定ができなかったから」「opinionated だから」とは言わない（設定項目は約100あり、差分は設定で減らせる。合わせた理由は規模と時期）。
-->

---

# mago format の対応

```diff
- declare(strict_types=1);    // PSR-12 が決めている形
+ declare(strict_types = 1);  // mago 1.42 の psr-12 プリセット
```

- psr-12 プリセットで `declare(strict_types = 1);` に整形されるのはバグだった
  - プリセットの設定が「空白を入れる」になっていた
- magoを導入した約3か月後、1.51.1で修正
  - https://github.com/carthage-software/mago/issues/2416

<!--
〜3:00 オチ。「規約をツールに合わせたら、合わせた先がバグだった」。笑いを待たずに次へ。ほかの差分が PSR-12 に合っているかには触れない。
-->

---

# mago lint指摘対応

- lint 専用のツールが無かったところに `mago lint` を入れた
- 既存のコードに **千件規模** の指摘

<!--
〜3:15 「mago で困った」ではなく「見えていなかったものが見えた」という効能として言う。件数の内訳は言わない（「千件規模」まで）。
-->

---

# mago lint指摘対応

- 自動修正には安全度があり、`--fix` だけなら safe しか当たらない → **安全なものから段階的に直せる**

<div class="safety">

| 安全度 | どんな修正か | 例 |
|---|---|---|
| safe | 意味を変えない | `$this` を使わないクロージャを `static` に<br>使っていない `use` を消す |
| potentially-unsafe | 意味が少し変わりうる | `declare(strict_types=1);` を足す<br>`in_array()` に `strict: true` を足す |
| unsafe | ロジックが大きく変わりうる | 中身が空のループを消す<br>（ループの条件にある関数呼び出しも消える） |

</div>

<span class="note">※そもそも自動修正が付いていない指摘もある</span>

<span class="note">出典: https://mago.carthage.software/latest/en/fundamentals/shared-reporting-options<br>https://github.com/carthage-software/mago/blob/1.65.1/crates/text-edit/src/lib.rs</span>

<!--
〜3:30 「--fix だけなら safe しか当たらない（--potentially-unsafe・--unsafe を付けたときだけ次の段階が当たる）。だから安全なものから段階的に直せる」と言い、次の枚の直し方につなげる。表は「下に行くほど意味が変わるリスクが大きい」を言う。safe の例（static クロージャ・使っていない use）は導入時に実際に一括で直ったもの。potentially-unsafe の例のうち strict_types は実際に baseline に入ったもの。in_array の `strict: true` は strict-behavior ルールの修正の例（mago は名前付き引数で足す）。unsafe の例（no-empty-loop）はうちのコードには無く、mago のルールから持ってきた例なので「たとえば」と言う。最後に「安全度とは別に、そもそも自動修正が付いていない指摘もある」と分けて言う。自動修正なしを安全度の一番下（いちばん危ない）のように言わない。件数は言わず「半分ほどに自動修正が付いていた」と濁す。
-->

---

# mago lint指摘対応

1. safe は `mago lint --fix` で一括適用
2. 残り（主に potentially-unsafe と自動修正なし）は baseline に退避
   - 今ある指摘を記録し、新しく増えた指摘だけを違反にする
3. baseline はリスクの低い順にリファクタリング

<!--
〜3:45 baseline の件数（導入時・現在とも）は出さない。baseline に入れたのは自動修正なし（名前付き引数、空チェック、引数が多すぎる など）と potentially-unsafe（strict_types の追加、テストのアサーションの書き方 など）。unsafe に当たる指摘は無かったので「unsafe を baseline に入れた」とは言わない。「リスクの低い順」はチームで独自に付けた段階（構文の機械的な置換 → 意味が変わりうる → 設計の変更）で、mago の安全度とは別。混ぜて言わない。
-->

---

# mago analyze

- mago analyze を試したら数千件規模の指摘、ほとんどが誤検知
  - mago には Laravel 用の公式プラグインがない
- 他にも`phpstan-strict-rules`, `phpstan-phpunit`などの互換性が気になった

→ 型チェックは **PHPStan＋Larastan のまま**

<!--
〜4:05 具体的な件数は言わない。「マジック」の例を聞かれたら Eloquent のプロパティ（モデルの列が実行時に決まる）と答える。スライドの phpstan-strict-rules・phpstan-phpunit は、「PHPStan の拡張は mago では読み込めないので、互換性も気になった」と一言だけ言う（誤検知の原因ではなく、同じ検査が足りない側の話。混ぜない）。Pest の話は出さない。「ほとんどが誤検知」と言い、「全部が誤検知」とは言わない（本物らしい指摘も少しあった）。「使えない」ではなく「Laravel には今はまだ合わなかった」。第三者の laramago はあるが、扱える範囲は一部なので「公式の」と付ける。
-->

---

# これから検討する

- mago guard
  - 互換性を保ちながらアーキテクチャテストを寄せられるか
- Worker による mago の拡張機能
  - 既存ツールで書いている独自のルールを mago に寄せられるか

<!--
〜4:20 2つとも「検証中・試作中」。置き換えが決まったとは言わない。スライドに数字は無いが、口頭で guard の数字（約3秒→約0.05秒）を言うなら「検証では」を付ける。ワーカーは「既存ツールで書いている独自のルールを寄せられるか」とぼかす（PHPStan のカスタムルールを移すとは言わない）。押していたら見出し2つだけ読んで流す。
-->

---

# まとめ

* うちのプロダクトの最終的な採用状況

| | 結果 | 理由になった条件 |
|---|---|---|
| format | 寄せた | リファクタリング中で、コード規約をツールに合わせられた |
| lint | 寄せた | baselineに退避し、リスクが少ない順にリファクタリング |
| 静的解析 | 見送り | Laravel 向けの拡張（Larastan）に頼っていて、誤検知が多い |

* magoに置き換えられた箇所ではスピードアップ効果があった

<!--
〜4:35 表は「結果」の列だけ読み、理由は「この条件だったから」とまとめて言う。「Laravel なら必ずこうなる」とは言わない（あくまでこの条件での結果）。アーキテクチャテストは「検証中」と一言添える。
-->

---

<!-- _class: message -->

# 「次は、magoを試すところから、始まる」

<!--
〜4:38 締めの一言。一拍置いて、ゆっくり読む。「試すなら手元で mago format --check と mago lint（どちらも書き換えない）」を口頭で添えてもよい。
-->

---

<!-- _class: promo -->

# PHPカンファレンス関西2026

- 日時：2027/1/16(土)
- 会場：京都リサーチパーク 4号館（JR丹波口駅から徒歩5分）
- 懇親会：当日 19:00〜21:00、アトリウム（1号館）※懇親会チケットが別に必要

![PHPカンファレンス関西2026](./images/kansai-2026-ogp.png)

https://2026.kphpug.jp/

<!--
〜4:45 名前は「2026」だが開催は2027年1月。懇親会は別チケット。出典: https://2026.kphpug.jp/timetable/（2026-12-08 確認）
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
〜4:48 「チケット販売中です。QR から買えます」。当日スタッフの募集は終わっているので触れない。
-->

---

# PHPerシールの申し込みは 12/19 まで

<div class="sticker">

<div>

- 参加者のアイコンで作る、交換用のシール
- **2026/12/19まで**に、次の2つが必要
  1. Peatix でチケットを購入
  2. 画像投稿フォームに投稿
- チケットを買うだけでは申し込みにならない

</div>

<div>

![PHPerシールの例（関西2025）](./images/kansai-phper-sticker-example.png)

<p class="caption">関西2025 のシールの例</p>

</div>

</div>

<span class="note">出典: https://2026.kphpug.jp/phper-sticker/</span>

<!--
〜4:52 「参加者のアイコンで作る PHPerシールは、12月19日までにチケットを買って、画像のフォームにも投稿してください。買うだけでは作られません」。画像は2025年の例で、今年のシールそのものではない。
-->

---

<!-- _class: profile -->

# 自己紹介

![profile](./images/my-sns-icon.jpg)

<div class="profile-body">

<p class="profile-name">おさない</p>

<p class="profile-handle">X: @000sak000</p>

- PHPカンファレンス関西2026 コアスタッフ

</div>

<!--
〜4:57 「おさないです。X は @000sak000。関西2026のコアスタッフもやっています。mago 触ってる方、ぜひ話しかけてください。ありがとうございました」
-->