---
marp: true
theme: my-slideshow-theme
paginate: false
style: |
  .kw { color: var(--color-accent); font-weight: 700; }
  .note { font-size: 20px; font-weight: 600; color: var(--color-muted); }
  .sub { display: block; margin-top: 12px; color: var(--color-muted); font-size: 26px; font-weight: 600; }
  section.refs ul { font-size: 0.55em; line-height: 1.35; }
  section.refs li { margin: 0.2em 0; word-break: break-all; }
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
  /* format の差分パターンをカードで並べる */
  .pats { display: grid; grid-template-columns: 1fr 1fr; gap: 14px 24px; margin-top: 10px; }
  .pats .pat { border: 2px solid var(--color-accent); border-radius: 12px; padding: 8px 16px; }
  .pats .pat.wide { grid-column: 1 / 3; }
  .pats .label { font-size: 22px; font-weight: 800; color: var(--color-accent); }
  .pats .cnt { font-size: 18px; color: var(--color-muted); font-weight: 600; margin-left: 8px; }
  .pats pre { font-size: 18px; margin: 6px 0 0; }
  /* 2つの選択肢を左右のカードで並べる */
  .qs { display: grid; grid-template-columns: 1fr 1fr; gap: 32px; width: 100%; margin-top: 24px; }
  .qs .q { border: 2px solid var(--color-accent); border-radius: 16px; padding: 24px 28px; text-align: left; }
  .qs .q.on { background: #eef6ea; }
  .qs .label { font-size: 30px; font-weight: 800; color: var(--color-accent); margin-bottom: 8px; }
  .qs .text { font-size: 26px; font-weight: 600; line-height: 1.5; }
---

<!-- _class: title -->

# PHP のプロダクトに mago を入れてみた<br>〜速さと、合わせ方と、見送ったもの〜

2026/12/08 PHPerKaigi mini #7

おさない

<!--
〜0:10 「自分たちのプロダクトに mago を入れてみた話をします」
-->
---

# この LT の目的

* Laravel のプロダクトに mago を入れて試した結果を共有すること
* 「ちょっと触ってみようかな」と思ってもらうこと

<!--
〜0:20 導入をすすめる話ではなく「試してみた報告」だと最初に言う。
-->

---

# mago とは

* PHP 向けの **Rust 製** 統合ツール（ツールチェーン）
  * 「A PHP toolchain, _oxidized_.」（公式サイト）
* 2025年12月に v1.0.0、2026年12月時点で 1.65

<!--
〜0:30 知らない人向け。「1年で 1.0 から 1.65 まで来ている」と更新の速さに一言触れる。
-->

---

# mago に組み込まれているツール

| コマンド | 役割 | 近いツール |
|---|---|---|
| `mago format` | フォーマッター | PHP-CS-Fixer / Pint |
| `mago lint` | リンター | PHPMD |
| `mago analyze` | 静的解析 | PHPStan / Psalm |
| `mago guard` | アーキテクチャテスト | Deptrac / PHPArkitect |

<!--
〜0:45 表を上から読む。「近いツール」は置き換えられるという意味ではなく、同じ領域という意味で言う。
-->

---

# mago の特徴

* **Rust 製で速い！**

* **1つのバイナリ・1つの設定で全部入り**
  * 1つのバイナリ・1つの設定ファイル（`mago.toml`）で全部入り

<!--
〜1:00 速さが14枚目「結果：速い」の伏線。「全部入り」は前の表を受けて一言で。
-->

---

# プロダクトに入れるきっかけ

<div class="quote2">

![松尾さんの発表 22枚目](./images/matsuo-22.png)
![松尾さんの発表 24枚目](./images/matsuo-24.png)

</div>

* PHPカンファレンス香川2026 の松尾篤さんの発表で mago を知る
* PdM が **速さ** に惹かれて「入れてみたい」→ まずは試してみることに

<span class="note">引用: 松尾篤「20年以上続くプロダクトでも使い続けられる静的解析ツールを求めて」22・24枚目</span>

<!--
〜1:20 左は公式のベンチマーク（WordPress で analyze 45倍・lint 29倍・format 56倍）、右は120万行超を約30秒。数字は松尾さんの発表の数字として言う。「全面移行はせず検証中」という温度感がうちと同じ。入れたいと言ったのは PdM で、決め手は速さ。
-->
---

# 導入・検証したもの

Laravel製のAPI（比較的小さめのコードベース）

| | 導入前 | 導入後 |
|---|---|---|
| format | php-cs-fixer| **mago format**|
| lint | なし | **mago lint**|
| 静的解析 | PHPStan＋Larastan | そのまま（analyze は見送り） |
| アーキテクチャ | Deptrac |（guard を検証中） |

<!--
〜1:45 「整形は CI に入っていなかった」をはっきり言う（14枚目「結果：速い」の伏線）。
-->

---

# format を移したら：php-cs-fixer と同じにならない

`psr-12` プリセットを選んでも、整形結果が変わる

<div class="bigdiff">

```diff
- declare(strict_types=1);
+ declare(strict_types = 1);
```

</div>

* 一括で当てたら **698 ファイル** が変わった
  * うち **650 ファイル** にこの declare の差分

<!--
〜2:05 declare の差分だけ見せる。698 は「整形と自動修正を一括で当てた」数字。「format だけで 698」とは言わない。バグだったことはここではまだ言わない（10枚目のオチ）。末尾カンマや改行など、ほかの差分には触れない（PSR-12 との関係が説明しにくく、不正確になりやすいため）。
-->

---

# どう乗り越えたか：規約をツールに合わせた

<div class="qs">
  <div class="q"><div class="label">A. ツールを規約に寄せる</div><div class="text">既存の書き方を守る<br>設定で mago を近づける</div></div>
  <div class="q on"><div class="label">B. 規約をツールに合わせる ✔</div><div class="text">mago の出力を<br>新しい規約にする</div></div>
</div>

* mago の formatter は「**opinionated by design**」（公式）
  * 元の書式を捨てて出し直す（Prettier・rustfmt と同じ）
* できた理由：コードベースが小さめ・**リファクタのフェーズ** だった
* 社内の大きなプロダクトでは **lint だけ** mago にした

<!--
〜2:35 二択を見せてから B を選んだと言う。整形だけのコミットに分けたことも口頭で添える。大きなプロダクトの名前は出さない。「設定ができなかったから」とは言わない。
-->

---

# 実は… declare の空白はバグだった

```diff
- declare(strict_types=1);    // PSR-12 が決めている形
+ declare(strict_types = 1);  // mago 1.42 の psr-12 プリセット
```

* PSR-12：declare は **スペースなし** で `declare(strict_types=1)`
* psr-12 プリセットの設定が **真反対** になっていた
* 導入の3か月後、**1.51.1 で修正**（mago の issue #2416）
* うちは合わせたばかりなので… 設定でスペースありに固定中

<!--
〜2:50 オチ。「規約をツールに合わせたら、合わせた先がバグだった」。笑いを待たずに次へ。②③が PSR-12 に合っているかには触れない。
-->

---

# lint を入れたら：既存コードに約1,300件の指摘

これまで lint 専用のツールは **なかった** → mago lint で初めて見えた

<div class="big">1,300件</div>

* error 275 / warning 663 / help 203 / note 201
* 例：`strict_types` の宣言が無い・`empty()` を使用・引数が多すぎる

<!--
〜3:05 mago のせいで困った、ではなく「linter を入れたら、見えていなかったものが見えた」という効能として言う。件数はレベルの内訳だけ読んで流す。
-->

---

# mago lint の自動修正には安全度がある

<div class="safety">

| 安全度 | 当てるフラグ | 公式の説明 | 件数 |
|---|---|---|---|
| **safe** | `--fix`（既定） | safe をすべて当てる | 467 |
| potentially-unsafe | `--fix --potentially-unsafe` | unsafe より低リスク・要確認 | 293 |
| unsafe | `--fix --unsafe` | 挙動が変わりうる・要レビュー | 0 |
| 自動修正なし | — | 人が判断して直す | 582 |

</div>

<span class="note">出典: mago 公式ドキュメント「Reporting and fixing options」。件数は mago 1.42 での再現値</span>

<!--
〜3:25 「safe だけが既定で当たる」「下に行くほど挙動が変わるリスクがある」「そもそも自動修正がないものもある」の3点。件数の列を指して「半分くらいは自動で直せる」。
-->

---

# どう対応したか：safe は即適用、残りは baseline

* **safe** は `mago lint --fix` で **その場で一括適用**
* **potentially-unsafe** と **自動修正なし** は **baseline** に退避
  * いまある指摘を記録し、**新しく増えた指摘だけ** を違反にする
* baseline は **リスクの低い順に** 後からリファクタリング

<!--
〜3:45 870 は「safe を当てたあとに残った件数」。内訳はおよそ、自動修正なし 580（名前付き引数、空チェック、引数が多すぎる など）＋ potentially-unsafe 290（strict_types の追加、テストのアサーションの書き方 など）。unsafe は 0 件なので「unsafe を baseline に入れた」とは言わない。残る 8 件は引数が多すぎる（設計を変えないと直らない）もの。
-->

---

# 結果：速い

| 同じコードに流す（キャッシュなし） | 時間 |
|---|---|
| php-cs-fixer（導入前の設定・1コア） | 約 16.8 秒 |
| php-cs-fixer（9コア並列） | 約 3.6 秒 |
| `mago format --check` | **約 0.1 秒** |
| `mago lint` | **約 0.1 秒** |

* CI でも mago のジョブは約14秒、**本体は約1秒**
* → 手動だった整形チェックを **全 PR で必須** にできた

<span class="note">Apple M5・php-cs-fixer 3.95・mago 1.52。ルールは完全には一致しないため単純比較ではない</span>

<!--
〜4:30 一番の山場。「1秒で終わるなら CI に入れない理由がない」。ルールが完全一致しないことは必ず言う。
-->

---

# analyze は合わなかった

* 速さは PHPStan の **約4倍**
* PHPStan ではほぼ指摘のないコードに **数千件規模** の指摘
* 原因：**Larastan にあたるものが無い**
  * Eloquent のマジックプロパティ・マジックメソッドを理解できない
  * Pest のクロージャ内の `$this` を理解できない
* → 型チェックは **PHPStan＋Larastan のまま**
  * Laravel のプロダクトには、今はまだ合わなかった

<!--
〜5:00 具体的な件数は言わない。「使えない」ではなく「Laravel には今はまだ合わなかった」。
-->

---

# 今後の展望

* **guard**：アーキテクチャテスト（Deptrac / PHPArkitect）を mago で
  * 検証では、ルール **24 本を全部** 書けて、**約3秒 → 約0.05秒**
* **ワーカー（拡張）**：PHP で書いた独自ルールを mago から呼ぶ
  * mago が PHP のワーカーを別プロセスで起動する仕組み
  * guard で書けないルールを補えるか試している
* **pun への乗り換え検討**：mago の解析ライブラリを使う Rust 製の統合ツール
  * Pint・Rector・PHPStan・**Larastan**・Composer の置き換えを掲げている
  * analyze で足りなかった Laravel 対応に期待。様子を見て検討

<!--
〜5:25 3つとも「検証中・検討中」。置き換えが決まったとは言わない。guard の数字は「検証では」を付ける。pun は「掲げている」と言い、できるとは断定しない（公式サイトの説明のみで未検証）。押していたら guard の数字だけ見せて流す。
-->

---

<!-- _class: message -->

# まとめ

<div class="sum">

format と lint は **入れてよかった**<br>
analyze は Laravel では **まだ様子見**<br>
まずは手元で一度 `mago format --check`

</div>

<!--
〜5:40 持ち帰りを読んで、自己紹介へ進む。お礼は最後の自己紹介で。
-->

---

<!-- _class: refs -->

# References

* 松尾篤「20年以上続くプロダクトでも使い続けられる静的解析ツールを求めて」PHPカンファレンス香川2026<br>https://speakerdeck.com/matsuo_atsushi/phpconkagawa-static-analysis-tools-for-long-lived-codebases-202605
* mago 公式サイト https://mago.carthage.software/
* mago GitHub https://github.com/carthage-software/mago
* Formatter https://mago.carthage.software/latest/en/tools/formatter/overview
* Formatter の設定（プリセット） https://mago.carthage.software/latest/en/tools/formatter/configuration-reference
* Baseline https://mago.carthage.software/latest/en/fundamentals/baseline
* Analyzer https://mago.carthage.software/latest/en/tools/analyzer/overview
* Guard https://mago.carthage.software/latest/en/tools/guard/overview
* Reporting and fixing options（自動修正の安全度） https://mago.carthage.software/latest/en/fundamentals/shared-reporting-options
* Extensions（ワーカー） https://mago.carthage.software/latest/en/extensions/overview
* pun https://punphp.com/docs

---

<!-- _class: profile -->

# 自己紹介

![profile](../../themes/my-sns-icon.jpg)

<div class="profile-body">

<p class="profile-name">おさない</p>

<p class="profile-handle">X: @000sak000</p>

- TODO: 所属・担当をどこまで出すか決める
- PHPカンファレンス新潟2026 コアスタッフ

</div>

<!--
〜5:45 自己紹介はこの枚だけ。「おさないです。X は @000sak000。新潟2026のコアスタッフもやっています。mago 触ってる方、ぜひ話しかけてください。ありがとうございました」
-->
