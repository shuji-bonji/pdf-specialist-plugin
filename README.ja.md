# pdf-specialist-plugin

[English](./README.md)

PDF 専門家サブエージェント **pdf-specialist** の統合プラグイン。
1 プラグインで「エージェント定義 + PDF Family 4 MCP サーバ + pdf-trust / pdf-publish / pdf-read Skill」が揃う（MCP・Skill とも依存宣言で自動導入）。

> 設計書: PDF 専門家エージェント設計書 パターン1（Claude サブエージェント構成）の実装。
> **現状 v0.4.0 も未実運用**。実行利用の結果で残る詳細（model・発火条件）を補正する。

## 構成

```
pdf-specialist-plugin/
├── .claude-plugin/plugin.json   # マニフェスト + dependencies
└── agents/pdf-specialist.md     # サブエージェント定義（委譲トリガー + 絶対規則）
```

**同梱物は無い。** MCP 4 サーバも Skill 2 つも `dependencies` で宣言し、同じ marketplace から
自動で入る（下記「すべて依存で入る」）。

## インストール

```
/plugin marketplace add shuji-bonji/claude-plugins
/plugin install pdf-specialist
```

依存 7 件（`pdf-trust` / `pdf-publish` / `pdf-read` + MCP プラグイン 4 つ）は自動で入り、install 出力の末尾に
列挙される。**Claude Code v2.1.110 以上**が必要（enable / disable が依存へ伝播するのは v2.1.143 以上）。

### 必要な環境設定

| 変数 | 対象 | 必須 | 内容 |
|---|---|---|---|
| `PDF_INPUT_DIRS`・`PDF_OUTPUT_DIR`（または設定ファイル） | pdf-reader・pdf-verify・pdf-writer | **必須**（reader 0.35.0〜、verify 0.36.0〜、writer 0.35.0〜） | 読むフォルダー（絶対パス。`:` 区切り、Windows は `;`）と、writer が書くフォルダー。設定が無いと、ファイルのパスを取る呼び出しはすべて断られる（`INVALID_ARGUMENT`・`LOCATIONS_NOT_SET`）。この plugin のように依存の MCP プラグインがサーバーを起動する場合は、3 サーバー共通の `~/.config/pdf-agent-stack/config.json` に `{"inputDirs": ["/絶対/パス"], "outputDir": "/絶対/パス"}` を書く |
| `PDF_SPEC_DIR` | pdf-spec | pdf-spec を使うなら必須 | 仕様 PDF コーパスのディレクトリ。未設定だと pdf-spec は起動失敗するが、他 3 サーバと Skill は動作する |
| `PDF_SPEC_CACHE_DIR` | pdf-spec | 任意 | pdf-spec v0.5.0+ が索引のディスクキャッシュを置く場所（既定 `${XDG_CACHE_HOME:-~/.cache}/pdf-spec-mcp`）。仕様ごとの初回の `search_spec` / 全走査の `get_requirements` は索引を構築し（6〜14 秒）、以後のサーバプロセスは 1 秒未満で読み戻す。`PDF_SPEC_CACHE=off` で無効 |
| `PDF_VERIFY_VERAPDF` | pdf-verify | 任意 | veraPDF 実行パス。無ければ PATH 探索 → 内蔵ルールに縮退 |
| `PDF_VERIFY_TRUST_ANCHORS` | pdf-verify | 任意 | 信頼アンカー証明書ディレクトリ。無いと verdict は use_with_caution 止まり |
| `PDF_WRITER_FONT` | pdf-writer | 日本語出力に実質必須 | 単一フェイス .ttf/.otf（Noto Sans JP static 版推奨） |

環境変数はシェル環境（launchd / .zshenv 等）に設定する。サーバーはこの plugin ではなく、依存として入る MCP プラグイン 4 つが起動する。各 MCP プラグインの `plugin.json` は次のとおり。

- pdf-reader-mcp・pdf-verify-mcp・pdf-writer-mcp：`env` を持たない。サーバーは、起動したホストの環境をそのまま受け継ぐ
- pdf-spec-mcp：`env` に `"PDF_SPEC_DIR": "${PDF_SPEC_DIR}"` を書いている。`${PDF_SPEC_DIR}` を置き換えるかはホストが決める。pdf-spec-mcp の README の表では、Claude Code のターミナルは置き換え、Grok Build 1.0.30 と、デスクトップアプリで「このコンピュータにリンク」したクラウドセッションは置き換えない。置き換えられずに届くと、pdf-spec は `PDF_SPEC_DIR is the unexpanded text "${PDF_SPEC_DIR}"` で始まる `REGISTRY_ERROR` を返し、`next_actions` の先頭でホストの設定に絶対パスを書くよう案内する（pdf-spec-mcp 0.6.2 から）

> [!WARNING]
> **Claude デスクトップアプリで「このコンピュータにリンク」したクラウドセッションでは、plugin のサーバーに `PDF_WRITER_FONT` と `PDF_SPEC_DIR` が届かなかった**（2026-11 の試用 E3）。Claude Code をターミナルで使う場合の話ではない。
>
> - pdf-writer：最初の生成が `FONT_REQUIRED` になる。呼び出しに `fontPath`（フォントの絶対パス）を渡せば生成できる。エラーの `next_actions` も同じ手を案内する
> - pdf-spec：`PDF_SPEC_DIR` が `${PDF_SPEC_DIR}` という文字列のまま渡り、`REGISTRY_ERROR` になる。呼び出しの引数で回避する手段は無い。E3 では、`PDF_SPEC_DIR` を明示して別に登録した pdf-spec で代わりに確かめた
>
> Grok Build 1.0.70（E4）でも plugin では同じ形になり、`config.toml` の MCP の登録に書いた値は展開された。

### バージョン要件

- pdf-verify-mcp **v0.7.0+**（evaluate_policy。pdf-trust の 4 値判定に必須）／
  **v0.10.0+ 推奨**（`verify_integrity` のリビジョン間オブジェクト単位差分。
  「署名後に何が変わったか」をオブジェクト単位で言えるようになる。4 値判定自体は不変）／
  **監査レポートには v0.17.0+ 推奨**（リビジョン一覧が全履歴かの `revisionChain`（v0.16.0）と、
  `startxref` の個数とリビジョン一覧の食い違いに説明が付いているかの
  `revisionCountAgreement`（v0.17.0）がフィールドになった。pdf-trust v0.7.0 は
  `notes` の散文照合ではなくこの 2 つを読む）／
  **署名の判定には v0.29.0+ 推奨**（v0.27.0 で証明書の有効期間と失効を検証できたタイムスタンプの時刻で
  判定するようになり（ISO 32000-2 §12.8.3.4.5・§12.8.3.4.6）、失効した署名者証明書はタイムスタンプが
  失効より前を示すときだけ `revoked_after_validation_time`、それ以外は `indeterminate` になった。
  v0.28.0 で `revocation_freshness`（既定 24 時間）より古い失効情報を `good` の根拠にしなくなり、
  v0.29.0 で JSON を文字数で切らなくなった。pdf-trust は v0.8.1 / v0.8.2 がこれを読む）
- pdf-reader-mcp **v0.10.0+** 推奨（`locate_objects` = オブジェクト番号 → ページ + 矩形。
  上の差分を位置に落とすのに要る）／**v0.11.0+** で逆方向も揃う
  （`extract_structured_text` の `includeBbox`（v0.38.x 以前は `include_bbox`）= **構造要素** → 矩形。
  「この段落に注釈」も人間が座標を指定せずに済む）／
  **読み取りには v0.14.0+ 推奨** —— テキストを返すツールが `scope` を載せるようになった。
  その答えの背後にある 2 つの読み（ページから文字を取り出すこと・その文字が Unicode に
  変換できるかを観測すること）のどちらが行われたかを言う。読みが行われなかった項目は
  `null` であり、`0` でも `false` でも `""` でもないので、「読んでいない」が
  「読んで無かった」に見えることが無くなった。`render_page` も、ラスタライズが終わらない
  ページでサーバを止めずに、そのページだけ止めて理由を出す／
  **暗号化文書の読み取りには v0.15.1+ 推奨** —— v0.15.0 から、空の利用者パスワードで鍵が導ける
  暗号化文書を復号して読む。v0.15.1 で、そうした文書に `summarize` の `next` が
  「先に復号せよ」と誤って助言していたのが直った／
  **v0.39.0+ 推奨** —— v0.39.0 で引数の名前が camelCase になり、エージェントは `includeBbox` で書いている。
  v0.39.0・v0.40.0 は旧名の `include_bbox` も受け付け、応答の最後に案内を足す
- pdf-writer-mcp **v0.15.0+** 推奨（preserveSignatures / tag_form_fields）。
  **v0.16.0+** で PDF 2.0 出力と PDF/A-4 / PDF/A-4f の器付け（`ensure_pdfa` の `flavour`）が入った／
  **v0.21.1+** で `ensure_tagged` が成功時にも「宣言を書いただけで適合は測っていない」warning を返す
  **v0.28.1+ 推奨** —— v0.27.0 で PDF/UA-2（`tagged: true` と `pdfVersion: "2.0"`）が書けるようになった／
  v0.28.0 から全ツールの結果に `output`（書いたファイルの版と宣言）が入り、エージェントは測る flavour を
  ここから決める／v0.28.1 で PDF/UA-2 の文書に足す注釈とウィジェットの `/Contents` を直した

- pdf-spec-mcp **v0.7.0+**（ISO 32000-1（`spec: "pdf17"`）の条文を引くなら必須 —— v0.6.2 まで
  この文書では `get_section` / `get_requirements` / `search_spec` が前後の節の文を含み、
  `get_tables` が全節で 0 件を返していた）／**v0.8.0+ 推奨**（`boundary` / `sectionsCutByPage` が、
  節の内容を見出しで切ったかページの端で切ったかを申告する。「表を見ていない」と「表が無い」を
  分けて読める）／**v0.9.0+ 推奨**（Annex の表に `caption` が付く（`Table F.5`・`Table Annex O.3`）。
  v0.8.0 まで `caption: null` で返り、ヘッダ行が同じ表が続くと連結されていた —— ISO 32000-1 の
  Annex F は 12 表あるのに 7 表で返っていた）

- **Node.js 20 以上。** 2026-08-27 のリリース（spec 0.6.0 / reader 0.13.0 / verify 0.18.0 /
  writer 0.21.0）で 4 サーバとも `engines.node` が `>=20` に揃った。reader は v0.12.0 まで
  Node 18 でも動いていた。サーバは `npx` で起動するので、対象は Claude Code を動かしている Node

各 MCP プラグインが `@latest` で接続するため通常は満たされる。`dependencies` にバージョン範囲は固定していない（下記）。

> 2026-08-27 のリリースは、**宣言に無い引数を拒否する**ようになった（それまでは黙って捨てられていた）。
> このエージェントが名指しする引数は `extract_structured_text` の `includeBbox`（reader 0.38.x 以前は
> `include_bbox`）だけで、宣言済みであることを確認済み。

## 使い方

メインエージェントに普通に依頼すれば、description の発火条件により pdf-specialist へ委譲される:

- 「この契約書 PDF、信用していい？」→ pdf-trust（profile=contract）
- 「この Markdown を PDF/UA 準拠のタグ付き PDF にして」→ pdf-publish
- 「タグ付き PDF で文書タイトルは必須？根拠条文は」→ pdf-spec 照会

## 設計原則（要点）

1. **verdict の上書き禁止** — 判定は evaluate_policy / veraPDF。エージェントは解説のみ
2. **宣言と適合の分離** — ensure_* を呼んだら対応 flavour の validate_conformance を必ず通す
3. **outputFile 必須** — 出力フォルダーからの相対のファイル名で渡す（writer 0.35.0〜）。base64 溢れ（数 MB → 数百万文字）を防ぐ
4. **縮退の明示** — 未接続 MCP の項目は「未実施」と明記
5. **二層応答** — 機械可読サマリ + 人間向けレポート

## すべて依存で入る

```json
"dependencies": [
  "pdf-trust", "pdf-publish", "pdf-read",
  "pdf-reader-mcp", "pdf-spec-mcp", "pdf-verify-mcp", "pdf-writer-mcp"
]
```

このプラグインが持つのはエージェント定義だけ。2 段階でそうなった。**どちらも原因は同じ**。

**v0.3.0 — Skill。** v0.2.0 までは `skills/` への**コピー同梱**で、[pdf-trust-skill](https://github.com/shuji-bonji/pdf-trust-skill) /
[pdf-publish-skill](https://github.com/shuji-bonji/pdf-publish-skill) から手で `cp -R` していた。
コピーは古くなる — 実際になった。install 済みプラグインは**自分のディレクトリの外を参照できない**
（symlink も submodule も install 後のキャッシュに乗らない）ので、選択肢は「同梱」か「依存」の
二択であり、ズレようがないのは後者。

**v0.4.0 — MCP サーバ。** マニフェストに 4 サーバを直書きしていたため、単体の MCP プラグインと
**同じコマンドだと判定されて skip** されていた（`/plugin` の Errors タブに出る）。さらに悪いことに、
MCP のツール名は `mcp__plugin_<プラグイン名>_<サーバ名>__<ツール名>` なので、
**プレフィックスが「重複判定でどちらが勝ったか」= 利用者が他に何を入れているかで変わる**。
静的な `tools` allowlist で両方に正しく書くことは不可能。依存宣言にすれば名前が一意に決まる。

これは見た目より重い問題だった: v0.3.0 までエージェントの allowlist は `mcp__pdf-reader__*` で、
公式の命名規則ではこれは**何にもマッチしない**。つまり **エージェントは PDF ツールを 1 つも
持っていなかった**。v0.4.0 で `agents/pdf-specialist.md` に完全なプレフィックスを書いた。

6 つとも**このプラグインと同じ marketplace 内**で解決されるため、
`allowCrossMarketplaceDependenciesOn` の登録は不要。バージョン範囲は固定していない
（各依存は marketplace エントリが提供する版に追随する）。固定するには marketplace 側に
`pdf-trust--v{version}` 形式の git タグが要り、これは現行のリポジトリ単位のリリースタグとは別の規約になる。

## 既知の未検証事項（実運用後に補正）

- [x] **依存解決は実測で動作**（2026-07-27・Claude Code v2.1.212）。クリーン状態からの
      `claude plugin install pdf-specialist@shuji-bonji` が `(+ 2 dependencies: pdf-publish, pdf-trust)`
      を報告／uninstall では pdf-trust が「自動導入された依存」として `claude plugin prune` の
      対象に挙がる（＝手動導入と区別されている）／pdf-specialist が有効な状態で pdf-trust を
      disable しようとすると拒否され、正しい順序のコマンドが提示される。
      **未検証なのは委譲の発火と日常運用の方**
- [x] **`tools` のワイルドカードは一致していなかった**（2026-07-27 発見）。公式の命名規則は
      `mcp__plugin_<プラグイン名>_<サーバ名>__<ツール名>` なので `mcp__pdf-reader__*` は
      何にもマッチせず、allowlist の結果 **エージェントは Read / Glob / Skill しか持っていなかった**。
      v0.4.0 で完全なプレフィックスを明記し、MCP を依存へ移して名前が環境に依存しないようにした
- [x] この plugin 自身の `plugin.json` の `env` は外した（2026-07-26）。当時はこの plugin が MCP サーバーを
      直接定義しており、別の plugin で `"${PDF_SPEC_DIR}"` が置き換えられずに届き、`REGISTRY_ERROR` に
      なることを確かめたため。v0.4.0 からはサーバーを依存の MCP プラグインに任せており、この plugin は
      `env` も `mcpServers` も持たない。`${VAR}` を置き換えるかはホストによって違う（「必要な環境設定」を参照）
- [x] **リモート接続のセッションでは、subagent から MCP が見えない**（2026-11 の試用 E3）。クラウドのセッションを
      Claude Desktop 経由で Mac に接続すると、plugin の MCP のツール名は `mcp__remote-devices__plugin_pdf-*` になり、
      `agents/pdf-specialist.md` の `tools`（`mcp__plugin_pdf-*`）に一致しない。subagent に見えるツールは
      Read / Glob / Skill だけになり、PDF を扱えない。ツール名の前置きはホスト側が付けるもので、この plugin の
      定義では変えられない。Grok Build 1.0.70（E4）では委譲でき、subagent の Trust Report の verdict と
      firedRules は親セッションで同じ検体を監査した結果と一致した
- [ ] 手元の Claude Code（リモート接続なし）から委譲したとき、subagent が MCP を呼べるか
- [ ] 委譲の発火精度（description の文言調整）
- [ ] model 指定（sonnet で十分か。仕様相談の比重が高ければ上位系へ）
- [ ] 複数 PDF 並列監査時の挙動

## ライセンス

MIT
