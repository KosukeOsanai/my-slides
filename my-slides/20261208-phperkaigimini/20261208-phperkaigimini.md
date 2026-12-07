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
  td:first-child, th:first-child { white-space: nowrap; }
  .safety td:nth-child(2) { white-space: nowrap; }
  .safety table { font-size: 24px; }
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

---

# mago とは

* PHP 向けの **Rust 製** 統合ツール
  * 「A PHP toolchain, _oxidized_.」（公式サイト）
* 1つのバイナリに
  * `mago analyze`（静的解析）／`mago lint`（リンター）／`mago format`（フォーマッター）
  * `mago guard`（アーキテクチャのルール）
* **Rust だから速い！**
  * Clippy（Rust のリンター）や OXC から影響を受けている

<!--
〜1:00 知らない人向けに30秒で。「Rust製で、並列に処理する作りなので速い」と添える。押したら影響元は省く。
-->

---
# magoに組み込まれているツール

---
# magoの特徴¥

---

---

# プロダクトに入れるきっかけ

* PHPカンファレンス香川2026（2026/05/09）
  * 松尾篤さん「20年以上続くプロダクトでも使い続けられる<br>静的解析ツールを求めて」
* その中で mago が紹介されていた
  * 120万行超のコードを試しに解析して **約30秒**
  * 全面移行はせず、これから検証という温度感
* → **うちでも試してみよう**

<span class="note">出典: speakerdeck.com/matsuo_atsushi（22〜24枚目付近）</span>

<!--
〜0:30 数字は松尾さんの発表の数字として言う。「温度感が同じ」でトーンを決める。
-->
---

# 導入・検証したもの

自社の Laravel 製 API（比較的小さめのコードベース）

| | 導入前 | 導入後 |
|---|---|---|
| format | php-cs-fixer（**手動のみ**） | **mago format**（CI で毎 PR） |
| lint | なし | **mago lint**（新しく増えた） |
| 静的解析 | PHPStan＋Larastan | そのまま（analyze は見送り） |
| アーキテクチャ | Deptrac | PHPArkitect（mago とは別に移行）。guard を検証中 |

<!--
〜1:25 「整形は CI に入っていなかった」をはっきり言う（9枚目の伏線）。
-->

---

# つまったところ①：php-cs-fixer と同じにならない

<div class="pats">
<div class="pat">
<div class="label">① declare の空白 <span class="cnt">ほぼ全ファイル</span></div>

```diff
- declare(strict_types=1);
+ declare(strict_types = 1);
```

</div>
<div class="pat">
<div class="label">② 末尾カンマが消える <span class="cnt">約360ファイル</span></div>

```diff
  public function __construct(
-     public readonly string $name,
+     public readonly string $name
  ) {}
```

</div>
<div class="pat wide">
<div class="label">③ 改行を行の長さで決め直す <span class="cnt">短ければ1行に・長ければ展開</span></div>

```diff
- event(new MessageSent(
-     userId: $userId,
-     success: true
- ));
+ event(new MessageSent(userId: $userId, success: true));
```

</div>
</div>

<span class="note">`psr-12` プリセットでも差分が出る。一括で当てたら 698 ファイルが変わった（①②の件数は mago 1.42 での再現値）</span>

<!--
〜2:05 ①②③を指しながら。①はほぼ全ファイル、②は約360ファイル。698 は「整形と自動修正を一括で当てた」数字。「format だけで 698」とは言わない。末尾カンマが消える理由（プリセットの仕様か）は未確認なので言わない。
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
〜2:45 二択を見せてから B を選んだと言う。整形だけのコミットに分けたことも口頭で添える。大きなプロダクトの名前は出さない。
-->

---

# つまったところ②：lint の指摘が大量に出る

lint は **新しく増えた** ので、既存のコードに指摘が大量に出る<br>ルールの指摘に **自動修正が付く** ことがあり、その修正に **安全度** がある

<div class="safety">

| 修正の安全度 | 当てるフラグ | 公式の説明 |
|---|---|---|
| **safe** | `--fix`（既定） | safe な修正をすべて当てる |
| potentially-unsafe | `--potentially-unsafe` | unsafe より低リスクだが要確認 |
| unsafe | `--unsafe` | 挙動が変わりうる。レビューが必要 |

</div>

* 自動修正が **付かない** 指摘もある（人が判断して直す）

<span class="note">出典: mago 公式ドキュメント「Reporting and fixing options」</span>

<!--
〜3:15 3段階をざっと。「safe だけが既定で当たる」「下に行くほど挙動が変わるリスクがある」「そもそも自動修正がないものもある」の3点だけ言う。
-->

---

# どう対応したか：safe は即適用、残りは baseline

* **safe** は `mago lint --fix` で **その場で一括適用**
  * 1,342 件中 760 件に safe な修正（potentially-unsafe・unsafe は 0 件）
* 自動で直せない指摘は **baseline** に退避
  * いまある指摘を記録し、**新しく増えた指摘だけ** を違反にする
* baseline は **リスクの低い順に** 手でリファクタリング

<div class="big">870 件 → 8 件</div>

<span class="note" style="display:block; text-align: center;">baseline の件数の推移（2026/11 時点）。1,342・760 は mago 1.42 での再現値</span>

<!--
〜3:45 870 は「自動修正のあとに残った件数」。中身の大半は自動修正がないもの（名前付き引数、空チェック、引数が多すぎる など）。残る 8 件は引数が多すぎる（設計を変えないと直らない）もの。「potentially-unsafe と unsafe を baseline に入れた」とは言わない（0 件だったため）。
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
* でも、PHPStan ではほぼ指摘のないコードに **数千件規模** の指摘
* 原因：**Larastan にあたるものが無い**
  * Eloquent のマジックプロパティ・マジックメソッドを理解できない
  * Pest のクロージャ内の `$this` を理解できない
* → 型チェックは **PHPStan＋Larastan のまま**
  * Laravel のプロダクトには、今はまだ合わなかった

<!--
〜5:05 具体的な件数は言わない。「使えない」ではなく「Laravel には今はまだ合わなかった」。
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
〜5:30 3つとも「検証中・検討中」。置き換えが決まったとは言わない。guard の数字は「検証では」を付ける。pun は「掲げている」と言い、できるとは断定しない（公式サイトの説明のみで未検証）。押していたら guard の数字だけ見せて流す。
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
〜5:50 持ち帰りを読んで、自己紹介へ進む。お礼は最後の自己紹介で。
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
〜5:55 自己紹介はこの枚だけ。「おさないです。X は @000sak000。新潟2026のコアスタッフもやっています。mago 触ってる方、ぜひ話しかけてください。ありがとうございました」
-->
