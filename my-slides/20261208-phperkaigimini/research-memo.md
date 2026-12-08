# 調査メモ — mago 導入事例 LT（`20261208-phperkaigimini`）

発表タイトル: **Laravel のプロダクトを mago にどこまで寄せられるか 〜寄せたもの、見送ったもの、これから〜**
持ち時間: 5分（PHPerKaigi mini の LT 枠。少し詰め気味で可）／ 社外向け
発表日・イベント名: **2026/12/08 PHPerKaigi mini #7**（現地・東京日本橋タワー。20:20 から LT 6本）

> ⚠️ このリポジトリは **public**。社内の issue 番号・private リポ名・社内のファイル名・社内の Slack などは、このメモにもスライドにも書かない。
> 社内の根拠は「社内の導入 issue」「社内の評価（2026-11）」のように書き、一次情報は社内で確認する。

---

## 1. このLTの目的・トーン

- 目的: **mago の導入を考えている人に、1つの事例を共有する**。「どんな条件のプロダクトで、どこまで寄せられて、どこで止まったか、なぜか」を見せ、聞き手が自分のプロダクトと比べられるようにする。「Laravel なら必ずこうなる」とは言わない（あくまでこの条件での結果）
- 事例の条件（スライド7枚目）: Laravel 製の API・比較的小さめ・リファクタリングのフェーズ・lint なし・PHPStan＋Larastan。各章の判断はこの条件に結びつけて言う（format → 小さめ・リファクタリング中だからコードを合わせられた／lint → lint が無かったので千件規模／analyze → Larastan に頼っていたので誤検知が多い）
- 経緯: 入れた理由は速さで、入れた理由は速さで、導入時の対象は format・lint だけ（analyze は導入時の issue で対象外と決めていた）。「どこまで寄せられるか」は入れたあとに出てきた問いで、最初からの目的ではない
- 「寄せる（統合）」は mago 公式が目的として明言しているわけではない（公式は「包括的なツールチェーン」「Three tools, one binary」まで）。自分たちの目線として言う
- トーン: 導入をすすめるのではなく **事例の共有**。良かったこと（速い）と、合わなかったこと（analyze）を同じ温度で話す
- 主役: **速さ**。山場は「つまったところ（format の差分）」と「結果：速い」
- 聴衆: 社外の PHP エンジニア。**mago を知らない人も多い** 前提 → 冒頭で mago の概要を入れる
- 持ち帰ってほしいこと: 「この条件では、format・lint は寄せられた。analyze は見送り、guard は検証中」「自分のプロダクトと比べるなら：コードを書き直せる規模・時期か／フレームワーク向けの PHPStan の拡張に頼っているか」「試すなら手元で `mago format --check` と `mago lint`（書き換えない）」
- 汎用的に言う: 事例の条件に関係しないツール名は出さない（テストの Pest、アーキテクチャテストの Deptrac・PHPArkitect、PHPStan の strict-rules）。analyze の原因は「フレームワークのマジックを解釈する拡張が無い」と言い、例を聞かれたら Eloquent のプロパティと答える

## 2. 話し方の方針・言わないこと

- 社内の issue 番号・リポ名・社内のファイル名は出さない。プロダクトは「自社の Laravel 製の API（比較的小さめ）」と言う
- analyze と PHPStan の **具体的な件数は出さない**（自社コードの品質指標と受け取られるため）。「数千件規模」「桁違い」とぼかす
- 「analyze は使えない」と断定しない。「Laravel のプロダクトには、今はまだ合わなかった」と言う（他フレームワークや素の PHP では事情が違う）
- 「Rust だから速い」は見出しとしては使う。台本では「Rust 製で、並列に処理する作りなので速い」くらいに添えて断定を弱める
- 「mago の formatter は設定項目が少ない」とは言わない（実際はプリセットとオプションがある）。言うのは公式の「opinionated by design」まで
- 発表者が理解していない内部の話（CI で mago のバージョンが揺れた件・safe fix の回帰修正など）は話さない
- 松尾さんの発表は **出典（タイトル・イベント・日付）を添えて** 紹介する。数字（120万行超を約30秒）は松尾さんの発表の数字として言う
- guard の数字は **社内の検証値**。「検証では」と前置きし、置き換えが決まったとは言わない
- php-cs-fixer と mago の速度比較は **ルールが完全には一致しない** ことを必ず添える

---

## 3. mago とは（一次情報: 公式サイト・GitHub）

- 公式サイトのキャッチコピー: 「A PHP toolchain, _oxidized_.」 本文は「static analyzer, linter, and formatter for PHP, written in Rust」（https://mago.carthage.software/ → latest/en/。2026-12-08 時点の最新は **1.65.1**（2026-12-06 公開））
- GitHub の一行説明: 「An extremely fast PHP linter, formatter, and static analyzer, written in Rust.」（https://github.com/carthage-software/mago）
- トップページの見出しは「Three tools, one binary」: **Analyze / Lint / Format** の3つ。ドキュメントのナビにはこれに加えて **Guard**（アーキテクチャのルール）がある
- 機能（README）: 高速（Rust 製）、lint（カスタマイズ可能なルール）、静的解析、多くの lint の自動修正、整形、意味的チェックなど
- 影響元（README の Inspirations）: **Clippy**（Rust の linter。網羅的な lint の考え方）、**OXC**（Rust で高速なツールチェーンを作る点）、**Hakana**（深い静的解析）
- 謝辞（Acknowledgements）: PHP-CS-Fixer、Psalm、PHPStan、PHP_CodeSniffer
- ライセンス: MIT と Apache-2.0 のデュアルライセンス
- 開発の勢い（松尾さんの発表 22〜23枚目より）: 2024年12月に v0.0.1、2025年12月に v1.0.0。2026-05-09 時点で 1.26.0 → 2026-12-08 時点で 1.65.1

### formatter の考え方（ツールの思想の話に使う）

- 公式: **「The formatter is opinionated by design.」** 既定は PER-CS。プリセットで PSR-12・Laravel・Drupal を選べる（https://mago.carthage.software/latest/en/tools/formatter/overview）
- 仕組み: 元の書式を捨て、構文木（CST）から規則どおりに出力し直す。Prettier・rustfmt・Black と同じやり方として紹介されている
- プリセット（configuration-reference）: `default`（PER-CS）／`psr-12`／`laravel`（Laravel Pint の laravel プリセット）／`drupal`。プリセットに個別のオプションを重ねると、個別指定が優先される
- PHP-CS-Fixer や Pint と **互換だとは書かれていない**（Pint は laravel プリセットの説明に名前が出るだけ）

### guard（https://mago.carthage.software/latest/en/tools/guard/overview）

- PHP プロジェクトのアーキテクチャの境界と構造の規約を強制する。公式の言い方では **deptrac や arkitect と同じ領域** を扱い、mago のパーサの上で同じバイナリとして動く
- 2種類: perimeter（層の間の依存の向き）と structural（命名・修飾子・継承・属性など）
- スライドでは「アーキテクチャテスト（Deptrac / PHPArkitect）」と併記する（Deptrac を使っている人が多いため）

### analyzer のプラグイン

- 公式ドキュメント（tools/analyzer/overview、extensions/analyzer/overview）には **Laravel への言及なし**
- 拡張（PHP で書けるプラグイン）の仕組みはあり、フレームワークの動的な戻り値・マジックプロパティなどを補える。ただし公式の Laravel 用プラグインは無い（社内の評価時点、2026-11）

### baseline（https://mago.carthage.software/latest/en/fundamentals/baseline）

- いまある指摘をファイルに記録し、以降はそれを無視して **新しく入った指摘だけ** を報告する
- 既存の指摘が多いプロジェクトへの導入や、ルールを段階的に厳しくする場面向けと公式に書かれている
- loose（既定）: (ファイル, コード, メッセージ) ごとに件数で記録。行がずれても一致しやすい／strict: 行範囲まで記録

---

### 公式のベンチマークと「1つのバイナリ・1つの設定」（2026-12-07 確認）

- Benchmarks（https://mago.carthage.software/latest/en/ の §02）: 「Measured against WordPress on the latest stable release of every tool.」。「×」は一番遅い比較対象が mago の何倍遅いか
  - 「mago の特徴」スライドに載せたのは **2026-12-06 更新の表**（発表者のスクリーンショットから表の部分だけ切り出した `images/mago-benchmarks.png`。2026-12-08 差し替え）
  - 以前の版で載せていた 2026-10-11 更新の表: 静的解析 mago 0.74s / Phan 115s / Psalm 51.9s（×155）、lint 0.33s / PHPCS 67.6s / PHP-CS-Fixer 59.9s（×206）、format 0.33s / Pretty PHP 28.2s（×86）
  - 表は自動で更新される。2026-12-06 更新の時点では 静的解析 0.79s / Phan 106s、lint 0.31s / PHPCS 58.7s、format 0.24s / Pretty PHP 29.6s
  - 松尾さんの発表（22枚目）の表は 2026-04-15 更新で、値が違う（×45・×29・×56）。混ぜない
- 1つのバイナリ: 公式サイトの導入手順「Install. One command. No PHP runtime required. Single static binary.」。見出しは「Three tools, one binary」
- 統合ツールの公式の言い方（2026-12-08 確認）
  - README: 「Mago is a comprehensive toolchain for PHP that helps developers write better code.」
  - README（Acknowledgements）: 「While Mago aims to offer a unified and faster alternative, these tools paved the way」（PHP-CS-Fixer・Psalm・PHPStan・PHP_CodeSniffer への言及）
  - 公式サイト §01 見出し「Three tools, one binary」（Analyze / Lint / Format）。フッター「The oxidized PHP toolchain」
  - FAQ に「What other PHP tools does Mago plan to replace?」の項がある（回答本文は未取得）
- 1つの設定: Configuration（https://mago.carthage.software/latest/en/guide/configuration/）「Mago reads its configuration from a single file, typically `mago.toml` in your project root.」。`mago.{toml,yaml,yml,json}` も読める

## 4. きっかけ: 松尾さんの発表

- 発表: 松尾篤さん（サイボウズ）「**20年以上続くプロダクトでも使い続けられる静的解析ツールを求めて**」
- PHPカンファレンス香川2026 レギュラートーク（2026-05-09）
- https://speakerdeck.com/matsuo_atsushi/phpconkagawa-static-analysis-tools-for-long-lived-codebases-202605
- 内容（文字起こしより。スライド番号は Speaker Deck のページ番号と一致することを 2026-12-08 に確認）
- スライドに貼った画像: Speaker Deck の配信画像 `files.speakerdeck.com/presentations/84e5a8e734b64f58915d2cfde9180e57/slide_{0,20}.jpg`（表紙と21枚目「今後に向けて注目しているMago」の章扉。1920x1080、ビューアの操作ボタンが写っていないもの）→ `images/matsuo-01.jpg`・`matsuo-21.jpg`（2026-12-08 本人の指定で 22・24枚目から差し替え）
  - 22枚目: mago は「Rust で記述された PHP 向け開発支援ツール」。1つのバイナリで analyze・lint・format。非常に高速
  - 24枚目: 120万行超のコードを試しに解析したところ **約30秒** で完了。一方で、今すぐ全面移行はせず、将来の候補・補完ツールとして検証中
  - 26枚目の比較表: 実行速度は mago ◎、既存コードとの相性は「要検証」
- この発表を聴講したのは **PdM**（発表者本人ではない）。PdM が速さに注目して「入れてみたい」と言い、**導入・検証は発表者（おさない）が担当** した（2026-12-08 本人確認）
- 松尾さんも「全面移行はせず、使えるかこれから検証」という温度感 → この LT の「試してみた」トーンとつながる

---

## 5. 導入したプロダクトと、入れたもの

- 自社の **Laravel 製の API**（比較的小さめのコードベース。整形対象の PHP は約1,100ファイル）
- 導入は 2026年7月（社内の導入 issue）
- 導入前
  - 整形: php-cs-fixer（PSR-12 ベースの設定）。**CI には入っておらず、手動で回すだけ**
  - Laravel Pint: 入ってはいたが、設定ファイルもなく、どこからも呼ばれていなかった（事実上未使用）
  - lint: 専用のツールは **なし**
  - 静的解析: PHPStan＋Larastan（＋strict-rules など）
- 導入後

| | 導入前 | 導入後 |
|---|---|---|
| format | php-cs-fixer（手動のみ） | **mago format**（`psr-12` プリセット）。CI で毎 PR |
| lint | なし | **mago lint**（Laravel・PHPUnit の統合を有効化）。CI で毎 PR |
| 静的解析 | PHPStan＋Larastan | **そのまま**（mago analyze は試したが見送り） |
| アーキテクチャテスト | Deptrac | PHPArkitect（mago とは別に移行）。mago guard で置き換えを検証中 |

- アーキテクチャテストの経緯（mago とは別の流れ）: mago 導入時（2026-07-13）は **Deptrac** → 2026-07-16 に Deptrac をやめて Pest の arch テストへ → 2026-08-20 に PHPArkitect を導入 → 現在は PHPArkitect のみ

---

## 6. つまったところ①: format の差分が大量に出た

- php-cs-fixer と mago format は **完全な互換ではない**。既存設定に一番近い `psr-12` プリセットを選んでも差分が出る
- 既存コードへ format（と lint の安全な自動修正）を一括で適用したコミット: **698 ファイル変更、+4,361 / −5,443 行**
- 一番わかりやすい例: **`declare(strict_types=1);` → `declare(strict_types = 1);`** が **650 ファイル**
  - php-cs-fixer の表記と mago（psr-12 プリセット）の表記が違う
- （※ この一括コミットには lint の safe fix も含まれる。「format だけで 698 ファイル」とは言わない。「整形と自動修正を一括で当てたら 698 ファイル」と言う）

### php-cs-fixer と mago format の違いの分析（2026-12-07 再現）

- 目的: 一括コミットには「流儀の違い」のほかに「php-cs-fixer の回し忘れ」と「lint の自動修正」が混ざる。流儀の違いだけを取り出す
- 手順
  1. 導入直前のコードに、導入前の設定の php-cs-fixer を流す → **252 ファイル** が変わった（手動運用で溜まっていたずれ。php-cs-fixer は当時の版が不明のため 3.95.33 で再現）
  2. その結果に、導入時と同じ **mago 1.42.0**（`psr-12` プリセット、導入時の `mago.toml`）の `mago format` だけを流す → **699 ファイル** が変わった
  3. 差分の塊（hunk）を、空白・改行・カンマ・括弧を無視して比べるスクリプトで分類した
- 結果（対象ファイル数。1つのファイルが複数に数えられる）

| パターン | ファイル数 | 例 |
|---|---|---|
| ① `declare` の `=` の前後に空白 | 699（全ファイル） | `declare(strict_types=1)` → `declare(strict_types = 1)` |
| ② 複数行の末尾カンマを削除 | 359 | コンストラクタ引数・配列の最後の要素の `,` が消える |
| ③ 短ければ複数行を1行にまとめる | 217 | `new Foo(\n a: 1,\n b: 2\n)` → `new Foo(a: 1, b: 2)` |
| ④ 長ければ1行を複数行に展開 | 96 | 長い引数リスト・`if` の条件を1つずつ改行 |
| ⑤ `fn (` → `fn(` | 28 | アロー関数のキーワードの後ろの空白 |
| ⑥ 演算子の位置・空白 | 36 | `\|\|` や `.` を行頭へ、`match` の `=>` の前で改行 |
| ⑦ 括弧の追加 | 15 | `a / b / c` → `( a / b ) / c`、連結を `( ... )` で囲む |
| ⑧ その他 | 数ファイル | `catch (A \| B $e)` → `catch (A\|B $e)`、`Type\|null` → `?Type`（3ファイル）、config の docblock のインデントなど |

- スライドでは ①②③④ を使う（③④は「行の長さで決め直す」としてまとめる）
- 注意
  - スライドの「698 ファイル」は実際の一括コミットの数字。分析の「699 ファイル」は php-cs-fixer を先に当てた後の数字（php-cs-fixer が `declare` を足したファイルの分だけ多い）。混ぜない
  - ①の「ほぼ全ファイル」は、実際の一括コミットでも 698 ファイル中 650 ファイル
  - ②の理由（`psr-12` プリセットの仕様か）は確認していない。スライドでも理由は言わない
  - 現在の mago（1.62）では結果が変わっている可能性がある

### ① declare の空白は psr-12 プリセットのバグだった（2026-12-07 確認）

- PSR-12 の 3章: 「Declare statements MUST contain no spaces and MUST be exactly `declare(strict_types=1)`」（https://www.php-fig.org/psr/psr-12/）
- mago 1.42.0（導入時）の `crates/formatter/src/presets.rs` では、psr-12 プリセットの `space_around_assignment_in_declare` が `true` だった。設定項目そのものは 1.42.0 にもあった
- 2026-10-02 に、社外の人が mago の issue #2416「PSR-12 preset incorrectly sets space-around-assignment-in-declare」を報告（https://github.com/carthage-software/mago/issues/2416 ）
- 2026-10-03 の **1.51.1** で修正。リリースノート「PSR-12 declarations: removes spaces around `=` in `declare` statements. (#2416)」
- 社内では、そのあと mago.toml に `space-around-assignment-in-declare = true` を書き足して、スペースありの書き方を固定している（2026-11-25 のコミット）
- LT で PSR-12 との関係に触れるのは **①だけ**。②〜⑧ は PSR-12 が決めていない箇所が多く、どれが準拠でどれが設定で変えられたかを壇上で言うと不正確になりやすいので触れない（catch の `A|B` は PSR-12 の例と違うが、数ファイルなので扱わない）
- 「mago は PSR-12 に準拠していない」「設定ができないから規約を合わせた」とは言わない。formatter の設定項目は約100あり（`mago config --show formatter`、1.45）、②の末尾カンマにも `trailing-comma` がある

### 設定を調整したら差分はどこまで消えたか（2026-12-07 再現）

- 条件: 導入直前のコード → 導入前の設定の php-cs-fixer（3.95.33）→ mago 1.42.0 の `mago format`。psr-12 プリセットに設定を重ねて、変わるファイル数を数えた
- 導入時に使えた設定だけを使った（1.42.0 と 1.65.1 の設定項目の差は `preserve_breaking_pipe_expression` の1つだけ）

| 設定 | 変わるファイル |
|---|---|
| psr-12 プリセットのみ（導入時と同じ） | 699 |
| ＋ `space-around-assignment-in-declare = false` | 482 |
| ＋ `trailing-comma = true` | 370 |
| ＋ `preserve-breaking-*` 系・括弧を残す・`fn (` の空白・`break-promoted-properties-list = false` | **323**（最小） |
| 上の設定で `trailing-comma = false` にした場合 | 450 |

- 最小の 323 ファイルの内訳: 末尾カンマ（＋空白・改行）だけの差 231、空白・改行・インデントだけの差 65（config のコメントのインデント 16 ファイルを含む）、それ以外 27（match や use の間の空行が消える、`string|null` → `?string` など）
- **末尾カンマは設定では保てなかった**。導入前のコードは末尾カンマが混在していた（複数行の閉じ括弧の前にカンマあり 971 か所・なし 517 か所、両方が混ざるファイルが 123）。mago の `trailing-comma` は「付ける / 付けない」の二択で、元の書き方を残す設定は無い。`true` なら約230ファイルに足し、`false` なら約360ファイルから消す
- `null-type-hint` も同様に、`?Type` と `Type|null` が混在していたため、どちらに寄せても差分が出る（`null_pipe` にすると差分のあるファイルは増えた）
- 数字は再現環境の値。実際の導入時のコミットとは一致しない
- PSR-12 と PER-CS の末尾カンマ（php-fig.org で確認）
  - PSR-12: 末尾カンマのルールは無い。4.5・4.7章の複数行の例は、最後の要素にカンマが付いていない
  - PER Coding Style 3.1 の 2.6章「Trailing commas」: 「If the list is split across multiple lines, then the last item MUST have a trailing comma.」（1行なら付けない）。冒頭で PSR-12 を「extends, expands and replaces」と書いている
  - mago のプリセットもこれに沿う: default（PER-CS）は `trailing_comma = true`、psr-12 は `false`（1.42.0 の presets.rs）
  - 導入時は「既存の php-cs-fixer の設定（PSR-12 ベース）に一番近い」として psr-12 を選んだので、カンマが消える側になった。default を選んでいれば末尾カンマの差分は減った可能性がある（プリセットごと変えた試算はしていない）
- スライドでは使わない（壇上で言うと不正確になりやすい。発表者の理解用）

## 7. コードをツールに合わせた

- 二択だった: **ツールを既存の規約に寄せる** か、**規約をツールに合わせる** か
- 選んだのは「規約をツールに合わせる」
  - 理由1: 他のプロダクトと比べて **コードベースが比較的小さい**
  - 理由2: ちょうど **リファクタリングのフェーズ** で、差分を受け入れやすかった
- 一括の整形は **ロジック変更のない整形だけのコミット** に分けた（レビューしやすく、`git blame` で追いやすい）
- ツールの思想とつながる: mago の formatter は「opinionated by design」で、元の書式を捨てて出し直す（Prettier・rustfmt と同じ）。gofmt・Prettier の文化と同じく「ツールが決めた形に寄せる」ほうが、ツールの良さを活かせる
- 対比（社外では名前を出さない）: 社内の **より大きなプロダクト** では、整形は php-cs-fixer のまま、**lint だけ mago** を入れた。コードベースの大きさで判断が分かれた

## 8. つまったところ②: lint の指摘が大量に出た

- php-cs-fixer は整形ツールなので、lint の観点はもともと無かった → mago lint は **新しく増えたもの**

### 自動修正の安全度（公式。https://mago.carthage.software/latest/en/fundamentals/shared-reporting-options 、1.65.1 時点）

| 安全度 | フラグ | 公式の説明 |
|---|---|---|
| safe | `--fix` | safe な修正をすべて当てる。**`--fix` だけなら safe しか当たらない** |
| potentially-unsafe | `--potentially-unsafe` | 「Less risky than unsafe but still worth a quick review.」 |
| unsafe | `--unsafe` | 「These may alter behaviour and need review.」 |

- 自動修正のない指摘もある（linter overview は「Most issues ship with an automatic fix」＝大半は修正つき）。**安全度は「修正が付いている指摘」の分類で、「修正なし」は安全度の段階ではない**（混ぜて表にしない）
- 安全度の定義（mago 1.65.1 のソース `crates/text-edit/src/lib.rs` の `Safety`。2026-12-08 確認。修正は既定で Safe）
  - Safe: 「The semantic meaning of the code is preserved.」
  - PotentiallyUnsafe: 「Likely safe, but changes semantics slightly or relies on heuristics.」
  - Unsafe: 「Requires manual user review. Valid code, but changes logic significantly.」
- ルールごとの安全度（同ソースの `crates/linter/src/rule/` を grep）
  - unsafe の修正を持つルールは `no-empty-loop` だけ（中身が空のループを消す。説明文「removing the loop also removes the evaluation of its header (function calls, assignments, increments), which can change behavior」）
  - potentially-unsafe: `strict-types`・`strict-assertions`・`assertion-style`・`strict-behavior`・`prefer-first-class-callable`・`str-contains`・`prefer-arrow-function` など15ルール
  - safe の例: `prefer-static-closure`・`no-redundant-use` など
- 導入時の safe 一括修正のコミット（format と同じコミット）では、クロージャへの `static` 付与が154行、使っていない `use` の削除が39行あった（差分の行数で確認。件数としてはスライドに出さない）
- **安全度と「指摘のレベル」は別の軸**。レベル（error / warning / help / note）は指摘の重さで、`--minimum-fail-level`（既定 error）以上で CI が落ちる。ルールごとに `mago.toml` の `level` で変えられる（https://mago.carthage.software/latest/en/tools/linter/configuration-reference）
- **baseline に入れられる指摘に制限はない**。`--generate-baseline` は見つかった指摘をすべて記録する（baseline のページ）。「動作に影響しない指摘は baseline に入れられない」は誤り（発表者の当初の理解。2026-12-07 に確認して訂正）

### 導入時の実際（mago 1.42 で導入直前のコードに再現。2026-12-07）

- format を当てたあとの lint の指摘: **1,342 件**（error 275 / warning 663 / help 203 / note 201）
  - 自動修正つき 760 件の内訳: **safe 467 件**、**potentially-unsafe 293 件**、unsafe **0 件**。自動修正なし **582 件**
  - ※ 当初「760 件すべて safe、potentially-unsafe は 0 件」と書いていたのは集計の誤り（2026-12-07 に JSON の `safety` を数え直して訂正）
  - 自動修正なしで多いもの: `literal-named-argument` 249、`no-empty` 111、`excessive-parameter-list` 47、`no-else-clause` 40
- `mago lint --fix` を当てたあとに残った件数を baseline に入れた → 再現では 874 件・435 エントリ（実際の baseline は 870 件・433 エントリで、ほぼ一致）
  - 残った 874 件の内訳: 自動修正なし 577、**potentially-unsafe 293**（`assertion-style` 165・`strict-assertions` 74・`strict-types` 49・`strict-behavior` 4・`prefer-first-class-callable` 1）、safe 4（`prefer-static-closure`）
  - `strict-types` や `assertion-style` が `--fix` で直らなかったのは、修正が potentially-unsafe だったから（`--fix` だけでは safe しか当たらない）
  - PR の記録（「Unsafe と Potentially Unsafe が対象」）と合う。正確には unsafe は 0 件で、baseline に入ったのは potentially-unsafe と自動修正なし
- 対応の流れ
  1. safe な修正は `mago lint --fix` で **その場で一括適用**
  2. 残りは **baseline に退避**（`mago lint --generate-baseline`）。新しいコードだけを違反扱いにする
  3. その後、baseline の指摘を **リスクの低い順に** 手で直した。リスクの段階（🟢 構文の機械的な置換 / 🟡 意味が変わりうる / 🔴 設計の変更）は **チーム独自の分類** で、mago の安全度とは別
- スライドでは「potentially-unsafe と自動修正なしを baseline に入れた」と言う。unsafe は 0 件なので「unsafe を baseline に入れた」とは言わない
- ⚠️ 下の baseline の件数（870 件・8 件など）は **スライドにもノートにも出さない**（2026-12-08 本人の指定）
- 数字（baseline ファイルの `count` の合計）: 導入時 **870 件**（433 エントリ。safe fix で自動修正した **後に** 残った件数）→ 2026-11-30 時点 **8 件**（6 エントリ）
  - 導入時に多かった指摘: `literal-named-argument` 155 エントリ、`strict-types` 49、`no-empty` 36、`excessive-parameter-list` 36 など
  - 残っているのは `excessive-parameter-list`（引数が多すぎる）だけ。設計を変える必要があるもの
- baseline の設定: `baseline-variant = "loose"`（行がずれても一致しやすい）

---

## 9. 結果: 速い

### 手元での計測（2026-11-30）

- 対象: 導入したプロダクトの既定ブランチのソース（app / config / database/factories / database/seeders / routes / tests）
  - php-cs-fixer は約1,190ファイル、mago は約1,070ファイル（mago はテスト用フィクスチャを除外する設定のため少し少ない）
- 環境: Apple M5（10コア）、PHP 8.5.12、php-cs-fixer 3.95.32、mago 1.52.0
- 条件: キャッシュなし、各3回

| コマンド | 1回目 | 2回目 | 3回目 | 平均 |
|---|---|---|---|---|
| php-cs-fixer（導入前の設定、1コア `--sequential`、`--dry-run --using-cache=no`） | 16.97s | 16.77s | 16.65s | **約16.8秒** |
| php-cs-fixer（9コア並列、`check --using-cache=no`） | 3.90s | 3.43s | 3.45s | 約3.6秒 |
| `mago format --check` | 0.16s | 0.11s | 0.11s | **約0.1秒** |
| `mago lint` | 0.11s | 0.11s | 0.12s | **約0.1秒** |

- 1コア同士で約150倍、相手が並列でも約30倍
- ⚠️ **ルールは完全には一致しない**（導入前の php-cs-fixer 設定は `@PSR12:risky`・`@PHP80Migration:risky` などの risky ルールも含む）。スライドに注記する
- 導入前の php-cs-fixer 設定には並列の指定がなかった → 当時の手動実行は 1コアの約17秒が実態に近い

### CI（GitHub Actions、直近30回の成功した実行の平均。2026-11 時点）

| ジョブ | 全体 | うちツール本体 | composer install |
|---|---|---|---|
| **mago**（format と lint） | **約14秒** | **format 1秒、lint 1秒未満** | 不要（mago 単体をインストール） |
| PHPStan | 約34秒 | 約14秒 | 必要 |
| Rector | 約31秒 | 約22秒 | 必要 |
| PHPArkitect | 約24秒 | 約2秒 | 必要 |

- mago のジョブの残りは checkout などの準備
- 導入前に整形のチェックが CI に無かったのは、速さが理由ではない（もともとチェックを入れていなかっただけ。CI 自体はあった。2026-12-08 本人確認）→ 「速いから CI に入れられた」とは言わない。言えるのは「毎 PR で回しても、mago のジョブは PR の待ち時間をほとんど増やさない」まで
- （社内の評価より）lint の全量はおおよそ 0.25 秒。ルールを足しても CI の時間は実質変わらない

---

## 10. analyze は合わなかった（社内の評価、2026-11）

- 速さ: 同じプロダクトで PHPStan（level 10）約22秒 → mago analyze 約6秒。**約4倍速い**
- しかし、PHPStan ではほぼ指摘のないコードに、mago analyze は **数千件規模** の指摘を出した（件数はスライドに出さない）
  - 大半はテストコード側
- 主な原因
  - **Larastan 相当がない** → Eloquent のマジックプロパティ・マジックメソッドを理解できず、`mixed` が連鎖する
  - **Pest** のクロージャの中の `$this` を理解できない
- PHPStan の拡張（Larastan・strict-rules・phpstan-phpunit など）は **読み込めない**
  - strict-rules は「偽陽性の原因」ではなく「同等の検査が足りない」側の話（混ぜて言わない）
- 公式の Laravel 用の解析プラグインは無い。第三者の laramago はあるが、扱える範囲は一部
- 本物らしい指摘も少しはあった → 「ほとんどが誤検知」と言う（「全部が誤検知」とは言わない）
- 判断: **mago analyze は入れない。型チェックは PHPStan＋Larastan に任せる**。公式の Laravel プラグインが出たら再評価

## 11. これから寄せたいもの（スライド16枚目）

3つとも「検証中・検討中」。置き換えが決まったとは言わない。

### guard を検証中（社内の評価、2026-11）

- アーキテクチャテスト（PHPArkitect）を mago guard に置き換えられるかを検証
- このプロダクトでは、ルール 24 本を **全部 guard で書けた**（違反 0 件で一致。わざと違反したファイルも検出できた）
- 実行時間: PHPArkitect 約3秒 → guard 約0.05秒
- 注意点: 名前の大文字・小文字を区別しない、「この名前空間に置いてはいけない」は回りくどい書き方になる、など
- **置き換えるかはまだ決めていない**

### ワーカー（拡張）の活用

- mago の拡張は、mago が外部のプログラムを **ワーカー（別プロセス）** として起動し、バイナリのプロトコルで通信する仕組み。PHP の SDK がある。linter のルールと analyzer のプラグインを書ける。formatter と guard には拡張の API が無い（https://mago.carthage.software/latest/en/extensions/overview）
- 導入された版: ニュース記事（https://phpnews.net/mago-extension-api）では 1.47。公式ドキュメントでは確認できていない → スライドに版は書かない
- 社内では、guard で書けないアーキテクチャのルール（例外つきの依存の禁止など）を、PHP で書く linter 拡張で試作して動いた（社内の別プロダクト、mago 1.61）
- linter の拡張は構文しか見ない。継承をたどる判定は analyzer のプラグインが要る（analyze を入れていないので未検証）

### pun への乗り換え検討

- pun: 「The ultrafast unified PHP toolchain.」（https://punphp.com/）
- 公式 docs（https://punphp.com/docs、2026-11-26 更新）: 1つの Rust バイナリで、PHP 8.3 以上のプロジェクトの整形・lint・解析と、Composer パッケージのインストールを行う。**Pint・PHP-CS-Fixer・Rector・PHPStan・Larastan・Composer の置き換え** を掲げる
- mago との関係: 「Pun uses Mago's parser and analysis libraries directly」（docs の Credits）。mago のルールやテストの fixture も移植している（GitHub README）
- 開発: GitHub の shipfastlabs/pun（MIT ライセンス）。リリース状況（正式版か）・版番号・速度の数値は記載なし
- 社内の検討（2026-12 時点）: 「正式リリースされたら、互換性と速度の向上を検討する」という issue がある
- スライドでの言い方: 「Larastan の置き換えまで **掲げている**」「analyze で足りなかった Laravel 対応に期待」。**置き換えられると断定しない**（サイトの説明のみで未検証）

---

## 12. 未確認・登壇前に確認すること

- [x] 発表日・イベント名（フォルダ名 `20261208-phperkaigimini`、タイトルスライド `2026/12/08 PHPerKaigi mini #7`）
- [ ] 自己紹介の箇条書き（所属をどこまで出すか）
- [ ] 松尾さんのスライドの紹介の仕方（スクリーンショットを使うなら、引用の範囲と出典の明記）
- [ ] 速度の数字を本番前に取り直すか（mago のバージョンが上がっている）
- [ ] 社内の数字（CI・guard・baseline）を社外で出してよいか、念のためチームに確認

---

## 参照した公式ドキュメント・資料

- mago 公式サイト: https://mago.carthage.software/
- mago GitHub: https://github.com/carthage-software/mago
- Formatter overview: https://mago.carthage.software/latest/en/tools/formatter/overview
- Formatter configuration reference: https://mago.carthage.software/latest/en/tools/formatter/configuration-reference
- Guard overview: https://mago.carthage.software/latest/en/tools/guard/overview
- Analyzer overview: https://mago.carthage.software/latest/en/tools/analyzer/overview
- Analyzer plugins: https://mago.carthage.software/latest/en/extensions/analyzer/overview
- Baseline: https://mago.carthage.software/latest/en/fundamentals/baseline
- Reporting and fixing options（自動修正の安全度）: https://mago.carthage.software/latest/en/fundamentals/shared-reporting-options
- Extensions（ワーカー）: https://mago.carthage.software/latest/en/extensions/overview
- pun: https://punphp.com/ ／ https://punphp.com/docs ／ https://github.com/shipfastlabs/pun
- 松尾篤「20年以上続くプロダクトでも使い続けられる静的解析ツールを求めて」（PHPカンファレンス香川2026）: https://speakerdeck.com/matsuo_atsushi/phpconkagawa-static-analysis-tools-for-long-lived-codebases-202605

## 社内の一次情報（社外には出さない。ここには場所だけ書く）

- 導入 issue と、その子 issue（2026-07）
- lint のルールを広げた issue（AI レビューの機械的な観点を CI へ移したもの）
- mago analyze と PHPStan の比較の issue（2026-11、結論: 入れない）
- mago guard と PHPArkitect の比較の issue（2026-11、open）
- 計測: 手元の計測（2026-11-30）、CI のジョブ時間（GitHub Actions の API で直近30回を集計）
