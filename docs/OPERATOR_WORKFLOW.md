# Operator Workflow

人間オペレーターの実ワークフロー・痛点・品質基準を保持する正本。

## 全体フロー (コンテンツ制作パイプライン)

1. シナリオ設計 (手動: ビート表 → セクションビート)
2. Yarn 執筆 (手動: VSCode + Yarn Spinner Extension)
3. 静的バリデーション (自動: Writer Cockpit / YarnContentValidator)
4. SO 同期 (自動: Writer Cockpit / YarnSOGenerator)
5. Unity 再生確認 (手動: ContentAuthoring シーン or Writer Cockpit から即再生)
6. 調整 (手動: Inspector + Yarn 編集)
7. ビルド (未設定)

## 工程ごとの痛点

### S-2 / Yarn 執筆
- wiki (docs/wiki/) は作成済み。加えて CONTINUATION.md を入口にして会話非依存で引き継ぐ
- 03a_ch1_section_beats.md は DRAFT v2 でユーザーレビュー待ち

### S-4 / SO 同期
- 旧痛点だった ChannelData 手動作成依存は解消
- 通常導線は `Tools > FoundPhone > Writer Cockpit`。`Refresh Nodes` → `Validate Then Sync` → `Apply/Play` の順に、Last Action と同期件数を同じ画面で確認する
- ただし DisplayName / Description / EnableHints など人間判断の値は Inspector 確認が必要
- 手動の代わりに batchmode から同期する場合は `docs/YarnEditingPipeline.md` の Step 4b（`ContentPipelineBatch` の `-executeMethod`）を参照。プロジェクトを別 Unity が開いていると batch はロックで失敗する

### S-5 / Unity 再生確認
- 微修正→手動検証ループが5セッション分の時間を消費した (session 13-17)
- 改善策: 値の調整は Inspector で自律的に行い、セッションに持ち込まない
- まず `DQT_Start` で導線確認し、その後に本編ノードへ進む
- Writer Cockpit の Save / autosave 欄は読み取り専用のファイル存在確認。セーブ削除・上書き・移行はここでは行わない

### S-6 / 調整
- ScriptableObject (.asset) とコード (.cs) のデフォルト値のずれが検出しにくい
- session 14 nightshift で .asset だけ膨張し、.cs の revert では戻らなかった

## 品質目標

- Ch1 が Day 単位でプレイアブルに前進している (通しプレイは SUBSEQUENT 発動時の検収段階で実施、常時目標ではない)
- 制作フローの摩擦が特定され、改善候補がリスト化されている
- UI の値調整はコード変更なしで完結する
- done 済み仕様から生まれる改善要望 (演出強化、Yarn からの細かな制御等) が FEATURE_REGISTRY.md に受け容れられる
- ライター (ユーザー) が Yarn で制御したい演出が、エンジン側の ENH として特定されている

## 手動工程 / 自動化禁止工程

- フォント/色/タイミングの感性調整: Inspector のみ。コード変更禁止
- ストーリーの品質判断: 人間レビュー必須
- モバイルビルドの実機確認: 実デバイス必須

## 運用ルール

- 「どこで困ったか」「何が痛点か」を一度説明されたらここへ固定する
- rejected でも工程が消えるとは限らない。代替運用が必要ならここへ残す
- 会話ログなしで作業再開できるよう、入口は `CONTINUATION.md` に統一する

## WritingPage の作品を追加する

WritingPage の読者表示で「HTMLとして保存」し、Unity の `Tools > Adventure > Prepare WritingPage HTML...` で開く[変換画面](../tools/prepare-adventure.html)に選ぶ。保存した `.adventure` を [Assets/Resources/Adventures](../Assets/Resources/Adventures) に置くと、次のタイトル起動から選べる。画像は埋め込みのまま取り込み、章の目次・前後移動・伏せ書きが動く。

ゲームブックでは `[事務所に入る](#事務所)` で同名見出しへ移動できる。[WritingPage の分岐デモ原稿](https://github.com/YuShimoji/WritingPage/blob/3245489957e96f406d89a71a47cf29f8b1ed8ff1/samples/gamebook-styled-demo.md)と同じく会話枠と地の文を混在できる。変換時にモデルも選ぶと `{variable:枚数}` が現在値になり、`[受け取る](#choice/take)` でその手の選択を実行する。次のノードIDと一致する章・見出しへ進み、一致しなければ今の原稿を更新する。

タイトルの「リンクと変数の見本」では、本文中の「三枚受け取る」を押すと受取記録が0枚から3枚に変わり、「枚数をゼロに戻す」が選べる。

実行するゲームは [Assets/Resources/AdventureModels](../Assets/Resources/AdventureModels) に SDK 対応のモデルまたは前提 JSON を置く。同梱例は[固定SDK版の「藍布の耳」](https://github.com/YuShimoji/NarrativeGen/blob/main/models/examples/blue-selvedge.json)および仮検証用 Wave 3B 4人前提 `wave3b-sample-premise.json`（「七人目の渡し賃」は WritingPage の記録版を同梱）。元ゲームの `perceptionPolicies` は固定 SDK の読込対象外。

## NarrativeGenのチャット試遊

1. Unity 6000.4.9f1でこのプロジェクトを開く。
2. `Tools > FoundPhone > Play NarrativeGen JSON...` で、NarrativeGenの [`models/examples/blue-selvedge.json`（藍布の耳）](https://github.com/YuShimoji/NarrativeGen/blob/main/models/examples/blue-selvedge.json) を選ぶ。
3. [固定の選択経路・期待フレーム](https://github.com/YuShimoji/NarrativeGen/blob/main/packages/tests/NarrativeGen.Tests/ScreenFrames/blue-selvedge.json) の順に、Gameビューのチャットで結末まで進める。Studioと場所・話者・段落・話題と行き先・旅の手帳・結末を照合する。終了時はPlay Modeを止める。Play Mode開始シーン設定は元に戻る。

Editor のチャット試遊は 6 選択で結末まで進め、Studio の場所・話者・段落・話題・手帳3件・依頼完了と照合済み（`79a6882`）。タイトルから開く新しい聞き込み画面にも同じ選択経路を使う。[3プロジェクトの申し送り](https://github.com/YuShimoji/NarrativeGen/blob/main/docs/OPERATOR_WORKFLOW.md#unitychatnovelgamewritingpageとの接続)。
