# PMBOK Edition Expansion Plan

作成日: 2026-06-16

## 目的

現行の第6版ITTO専用アプリを、同一リポジトリ内で第6版・第7版・第8版を切り替えて閲覧できる関係マップへ拡張する。

公開表示名は次に変更する。

```text
PMBOK® Guide Relationship Explorer
Unofficial PMP® certification study aid.
```

第6版は既存のITTOマップを維持する。第7版・第8版は第6版のITTO形式へ無理に変換せず、それぞれの版の構造に合わせた関係マップとして実装する。

## 前提

- このリポジトリは release-managed であるため、実装作業は `codex/` プレフィックスの開発ブランチで行う。
- この文書は内部開発計画のため、`main` への直接追加を許容する。
- PMI公式資料の本文、表、図、詳細説明をそのまま再録しない。
- 画面上の表現は「公式」「認定」「保証」を示唆しない。
- 「準拠」は内部要件名として扱い、公開UIでは必要に応じて `based on`、`overview`、`relationship map` のような控えめな表現を使う。
- 表示言語は英語・日本語のみとする。内容の正誤確認が難しいため、既存の第6版を含めて簡体字中国語表示は廃止する。

## 公式情報ベースの整理

### 商標・表記

- `PMBOK® Guide` を使う。
- `PMP® certification` を使う。
- `PMP` 単体を名詞のように使う表現は避ける。
- attribution statement をフッター、README、NOTICEに置く。

推奨文:

```text
PMI, PMP, and PMBOK are registered marks of Project Management Institute, Inc.
This site is an unofficial study aid and is not affiliated with, endorsed by, or sponsored by PMI.
```

### 版ごとの構造

| Edition | 主な整理軸 | このアプリでの扱い |
|---|---|---|
| Sixth Edition | 49 processes, inputs, tools and techniques, outputs | 既存ITTOマップを維持 |
| Seventh Edition | 12 principles, 8 performance domains, Models/Methods/Artifacts | 原則・ドメイン・MMAの関係マップ |
| Eighth Edition | 6 core principles, 7 performance domains, focus areas, process guidance | 原則・ドメイン・Focus Areas・非規範的プロセスガイダンスの関係マップ |

## UI方針

### ヘッダー

右上のコントロールは次の順序にする。

```text
[Edition select] [Language select]
```

`Edition select` は現在の `language-control` と同じ視覚スタイルで実装する。配置は言語ドロップダウンの左。

英語表示例:

```text
Edition
PMBOK® Guide Sixth Edition
PMBOK® Guide Seventh Edition
PMBOK® Guide Eighth Edition
```

日本語表示例:

```text
版
PMBOK® Guide 第6版
PMBOK® Guide 第7版
PMBOK® Guide 第8版
```

言語セレクタの選択肢は英語・日本語の2つだけにする。既存の `zh-CN` ロケール、簡体字中国語ラベル、簡体字中国語の免責文は削除する。

タイトルは全版共通で表示する。

```text
PMBOK® Guide Relationship Explorer
Unofficial PMP® certification study aid.
```

版ごとの補足説明はサマリー文で切り替える。

- Sixth: `Explore Sixth Edition ITTO relationships around the selected node.`
- Seventh: `Explore Seventh Edition principles, performance domains, and models, methods, and artifacts.`
- Eighth: `Explore Eighth Edition principles, performance domains, focus areas, and process guidance.`

### 状態管理

既存のクライアントルーターなし構成を維持する。

- URLクエリ: `?edition=sixth|seventh|eighth`
- 既存の `?lang=...` は維持
- 既存の `?node=...` は選択中エディションのノードIDとして扱う
- localStorage keyを追加: `pmbok-edition`
- 無効なeditionは `sixth` へフォールバック
- 無効なnodeはエディションごとのデフォルトノードへフォールバック

### 主要画面

現行の3カラム構成は維持するが、左パネルと詳細タブは版ごとに変える。

| Edition | 左パネル | 中央 | 右パネル |
|---|---|---|---|
| Sixth | Process Matrix | ITTO graph | Inputs / Tools & Techniques / Outputs / Updates |
| Seventh | Domain / Principle Matrix | Edition graph | Principles / Domains / Models / Methods / Artifacts |
| Eighth | Domain / Focus Area Matrix | Edition graph | Principles / Domains / Focus Areas / Process Guidance |

## データ設計

### ファイル構成案

```text
src/data/pmbok-sixth.json
src/data/pmbok-seventh.json
src/data/pmbok-eighth.json
src/data/editions.ts
```

既存の `src/data/itto.json` は初期実装では残してもよいが、最終的には `pmbok-sixth.json` に移す。移行時は差分が大きくなるため、第6版データの内容変更を伴わないファイル移動として扱う。

### 型設計案

既存の `IttoGraph` を第6版専用名として残し、上位に汎用グラフ型を追加する。

```ts
type EditionId = "sixth" | "seventh" | "eighth";

type EditionNodeType =
  | "process"
  | "artifact"
  | "technique"
  | "principle"
  | "performanceDomain"
  | "model"
  | "method"
  | "focusArea"
  | "processGuidance";

type EditionRelation =
  | "input_to"
  | "outputs"
  | "updates"
  | "uses"
  | "supports"
  | "applies_to"
  | "maps_to"
  | "contains"
  | "references";
```

第6版固有の `knowledgeArea` / `processGroup` は残す。第7版・第8版では `domain`, `category`, `editionSection`, `sourceKind` のような任意メタデータで表現する。

## 第7版データ方針

第7版はITTOではなく、以下のノード群に分ける。

- 12 principles
- 8 performance domains
- Models
- Methods
- Artifacts

関係は次のように表現する。

```text
principle -> supports -> performanceDomain
model/method/artifact -> applies_to -> performanceDomain
model/method/artifact -> maps_to -> principle
```

初期リリースでは公開情報で確認できる高レベル構造を中心に置く。各項目の説明文は独自の短い要約にし、PMBOK® Guide本文の再録は避ける。

## 第8版データ方針

第8版は以下のノード群に分ける。

- 6 core principles
- 7 performance domains
- Focus Areas
- Process Guidance
- 必要に応じた Models / Methods / Artifacts

関係は次のように表現する。

```text
principle -> supports -> performanceDomain
performanceDomain -> contains -> focusArea
focusArea -> references -> processGuidance
processGuidance -> applies_to -> performanceDomain
```

第8版のプロセスガイダンスは非規範的な扱いとし、第6版の49プロセスITTOと同等の公式プロセスマトリックスとして表示しない。

## 実装ステップ

### Phase 1: 表示名・商標表記の修正

対象:

- `index.html`
- `src/i18n/locales.json`
- `README.md`
- `NOTICE.md`
- `SPEC.md`

作業:

- タイトルを `PMBOK® Guide Relationship Explorer` に変更
- サブタイトルを `Unofficial PMP® certification study aid.` に変更
- `PMBOK Guide` を原則 `PMBOK® Guide` に変更
- trademark noticeを registered marks 表記へ更新
- 既存の簡体字中国語ロケールを削除し、英語・日本語のみをサポート対象にする
- 既存URLやリポジトリ名は変更しない

### Phase 2: Edition selector追加

対象:

- `src/App.tsx`
- `src/i18n/index.ts`
- `src/i18n/locales.json`
- `src/styles/app.css`

作業:

- `EditionId` と `EDITION_OPTIONS` を追加
- `edition` state、URLクエリ、localStorageを追加
- 版セレクタを言語セレクタの左に追加
- 選択版が変わったら、選択ノードとフィルタをその版のデフォルトへリセット
- edition変更時に `history.replaceState` でURLを更新

### Phase 3: 汎用グラフ基盤

対象:

- `src/types/graph.ts`
- `src/graph/graphIndex.ts`
- `src/graph/selectors.ts`
- `src/components/SearchBox.tsx`
- `src/components/GraphView.tsx`
- `src/components/DetailPanel.tsx`

作業:

- 第6版専用ロジックと汎用ロジックの境界を分ける
- `buildProcessView` / `buildArtifactView` / `buildTechniqueView` は第6版用として維持
- 第7版・第8版用に `buildEditionMapView` を追加
- 検索対象を版別に切り替える
- 詳細タブの表示を版別に切り替える

### Phase 4: 第7版データ追加

対象:

- `src/data/pmbok-seventh.json`
- `src/i18n/locales.json`
- `scripts/validate-edition-data.mjs`

作業:

- 12 principles、8 performance domains、MMA概要ノードを追加
- 英語・日本語ラベルを追加
- 関係エッジを追加
- バリデーションで件数、重複、未翻訳、未接続ノードを検査

### Phase 5: 第8版データ追加

対象:

- `src/data/pmbok-eighth.json`
- `src/i18n/locales.json`
- `scripts/validate-edition-data.mjs`

作業:

- 6 core principles、7 performance domains、Focus Areas、Process Guidance概要ノードを追加
- 英語・日本語ラベルを追加
- 関係エッジを追加
- 第8版のプロセスガイダンスを第6版ITTOと混同しないラベル・凡例にする

### Phase 6: ドキュメント・QA

対象:

- `README.md`
- `SPEC.md`
- `NOTICE.md`
- `.github/workflows/pages.yml`

作業:

- `npm run validate:data` を全エディション対応に変更
- `npm run build` を維持
- READMEに版切替とデータ範囲を記載
- NOTICEに第7版・第8版を含む免責を追加
- GitHub Pages公開後に第6/第7/第8版の表示を確認

## 検証基準

- `npm run validate:data` が第6版・第7版・第8版すべてを検証する
- `npm run build` が通る
- 右上で版セレクタが言語セレクタの左に表示される
- 第6版選択時、既存の49プロセスITTO挙動が壊れていない
- 第7版選択時、ITTOではなく原則・ドメイン・MMA中心の表示になる
- 第8版選択時、原則・ドメイン・Focus Areas・Process Guidance中心の表示になる
- `?edition=seventh&lang=ja` のようなURLで初期表示が復元される
- 無効な `edition` / `node` パラメータでクラッシュしない
- 英語・日本語でヘッダー、セレクタ、詳細タブ、免責が崩れない
- `?lang=zh-CN` や保存済み `zh-CN` localStorage があっても英語または日本語へ安全にフォールバックする

## 工数見積もり

高レベルの関係マップとして実装する場合:

| 作業 | 目安 |
|---|---:|
| 表示名・商標表記の修正 | 0.5日 |
| Edition selectorと状態管理 | 0.5-1日 |
| 汎用グラフ基盤への拡張 | 1.5-2.5日 |
| 第7版データ初期投入 | 1-2日 |
| 第8版データ初期投入 | 1-2日 |
| 英日ラベル・免責・README/SPEC更新 | 1日 |
| QA・ビルド・表示確認 | 1日 |
| 合計 | 6-10日 |

PMBOK® Guide本文相当の詳細粒度まで広げる場合は、内容確認・許諾・レビューが必要になるため、2-4週間以上を見込む。

## リスクと対応

| リスク | 対応 |
|---|---|
| 第7版・第8版を第6版ITTOと同一形式に見せてしまう | 版別のノード種別、凡例、詳細タブを分ける |
| PMI公式・認定と誤認される | タイトル下、フッター、NOTICEに非公式表記を維持 |
| PMI著作物の再録になる | 詳細本文・表・図のコピーを避け、独自要約と高レベル関係に留める |
| 既存第6版機能が壊れる | 第6版専用ビルダーとバリデーションを維持してから汎用化する |
| 簡体字中国語を残して内容確認不能な表示が公開される | `zh-CN` ロケール、URL復元、localStorage復元、README/NOTICEの中国語文を削除またはフォールバック対象にする |
| 翻訳JSONが肥大化する | 英語・日本語のみを維持し、editionごとの翻訳セクションに分割する案をPhase 4以降で検討 |

## 参照元

- [PMI PMBOK® Guide](https://www.pmi.org/standards/pmbok)
- [PMBOK® Guide - Seventh Edition FAQs](https://www.pmi.org/-/media/pmi/documents/public/pdf/pmbok-standards/pmbok-guide-public-faqs-1-july-2021.pdf?v=18e3382e-0c61-4b86-b0e8-daaf5ea2b13d)
- [PMI Trademark Usage Guidelines](https://www.pmi.org/-/media/pmi/documents/public/pdf/governance/intellectual-property-proper-use-guidelines.pdf)
- [PMI List of Marks](https://www.pmi.org/-/media/pmi/documents/public/pdf/about/press-media/list-of-marks.pdf)
- [PMI Permissions](https://www.pmi.org/permissions)
