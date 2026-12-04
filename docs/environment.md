# Environment

最終更新: 2026-12-03

このファイルは共有可能な環境・検証条件だけを保持する。現在地・判断待ち・次の一手はルート直下の `CONTINUATION.md`、履歴はGit、監修判断は`docs/SUPERVISOR_REPORT.md`を参照する。

## 実行基準

| 項目 | 現在値 |
|---|---|
| Unity | 6000.4.9f1 |
| C# / scripting | Unity project defaults |
| Yarn Spinner | 3.1.3 |
| 改修前の基準 | `main@4c09dcd` |
| NarrativeGen Unity SDK | `com.yushimoji.narrativegen@f5a5ef5`（Git revision固定。`ScreenFrameBuilder` + Wave 3B `PremiseStoryGenerator` 4人近似探索・伝達力学を含む） |
| 制作入口 | WritingPage の読者HTMLは `Tools > Adventure > Prepare WritingPage HTML...`、Yarn は `Tools > FoundPhone > Writer Cockpit` |
| 実行シーン | `TitleScene` に作品一覧・読書・聞き込み、`ContentAuthoring` / `DebugChatScene` に FoundPhone 本編 |
| Windows x64 | `f5a5ef5` 追従後に標準の3シーンで `Builds\Windows\Adventure.exe` ビルド成功（エラー0）。旧版960×720 Playerでリンク動作は確認済み |
| Bridge candidate | `origin/codex/sites-authoring-bridge-v1@e059e4b`、main未統合 |
| Sites static input | `sites/foundphone-demo/` |
| Sites access | Version 1 deployed、Owner-only / custom user 1 / group 0 |

## 最新の受入済み基準

- 2026-07-26 main development readiness:
  - Unity 6000.4.9f1 batch open: 39 packages、Tundra success、334 evaluated、return code 0
  - Yarn validator: `errors=0 / warnings=0 / info=3`; 11 files、74 nodes、24 `#line:` tags、42 variables
  - Writer Cockpit navigation targeted EditMode: 14/14 pass
  - Sites static validatorとMkDocs strict build: pass
  - tracked code / Yarn / scene / asset / package差分なし
- 2026-07-27 bridge candidate:
  - exact `e059e4b`をUnity 6000.4.9f1でcompile、return code 0
  - targeted Editor tests 18/18 pass
  - Writer Cockpitと`Export Sites Preview Package`を可視Editorで確認
  - fixture/generated Package v1のHTTP 200、MIME、`nosniff`、`no-store`、browser開始、console warning/error 0
  - candidateはmain未統合。PR、merge、deploy、Sites access変更なし
- Sites hosted runtime:
  - Version 1 sourceとdeployment success、Owner-only accessを確認
  - local runtimeで両分岐、restart、keyboard、focus、ARIA、320–430px、禁止機能監査をpass
  - Owner sign-in後のhosted本文reviewは未実施

## 読書・ゲームブック・セーブの検証

- 2026-12-03 NarrativeGen SDK `f5a5ef5` 追従（Wave 3C-1、`adventure-reader`）: Unity 6000.4.9f1 で EditMode 92/92、PlayMode 16/16（`TitleScene` 上の `AdventureReader` で `blue-selvedge.json` 6手・場所・話者・手帳3件・依頼完了、および仮検証 `wave3b-sample-premise.json` 4人 bounded 前提の結末到達を確認）、Windows x64 Player（`Builds\Windows\Adventure.exe`）ビルド成功（エラー0）。
- Unity 6000.4.9f1、`adventure-reader` 初期記録。EditMode 91/91、PlayMode 15/15。日記・聞き込み4作14章6図版、ゲームブックの見出しリンクと復帰、日本語の変数表示と SDK 選択、固定経路6手の「藍布の耳」、従来のYarn・セーブを確認。1200×800 と 390×844 の実画面で段組・縦積みと場面アニメーションを確認。

- SDK `43dc307` のチャット試遊は、フレームの各行をチャット履歴と照合。2026-11-27に「藍布の耳」の6選択をEditor実画面でも確認（`79a6882`）。NarrativeGen側ではC#とTSの4経路のフレームが一致（.NET 44/44）。
- 2026-11-26、SDKの.NET試験38/38。Studioの現行3作の各1経路が終端に到達し、「藍布の耳」の属性条件と「潮待ちの石段」の時刻条件を通過。Unity PlayModeは7/7。「六目の分銅」の話者名と本文を照合し、`look_baker` → `tell_baker_clerk` → `look_clerk` → `verify_baker` で結末に到達。試遊はセーブファイルを作らず、同じ実行で既存6件も通過。

- 2026-11-25、Unity 6000.4.9f1でセーブ EditMode 8/8、既存チャットとセーブ PlayMode 4/4。セーブファイルの新規作成・上書き・読込、タイトルから通常チャットに入り保存と再読込を確認。
- NarrativeGen C# SDK .NET 35/35。チーズバーガーの生成モデル2本で知覚イベントの有無、次の選択肢、0.1と0.12を展開した本文を照合。
- C# SDKとTypeScript版で、生成5モデルの初手ごとに次の先頭選択肢を選ぶ12経路を比較。場面ID、選択肢ID、イベントID、展開本文が一致した。
- SDK固定参照後、Unity PlayMode 5/5。実際の `cheeseburger-weight.json` を既存チャットに読み込み、探偵Aの `look_detective_a` → `verify_detective_a` で終端へ到達。同じ実行で既存回帰4件を確認。
- 分岐スレッドの同じIDへのロード後再入場、取得情報の保持、持ち帰り選択、終了時のクリアをC#回帰試験で確認。

## Package Managerと起動条件

- `tools/run-unity.ps1`は`ProjectSettings/ProjectVersion.txt`からUnityを選び、呼び出し元に`ALLUSERSPROFILE`がない場合だけ子プロセスへCommonApplicationDataを設定する。user / system環境変数は変更しない。
- 過去のfresh resolveの`path undefined`はpackage JSONではなく、標準Windows環境変数の欠落が直接原因。wrapper経由ではProjectCacheなしからresolve、39 packages登録、compileに到達済み。
- `Packages/manifest.json` / `packages-lock.json`の削除や手動再生成を通常の復旧手順にしない。依存契約を変える場合は別スライスとして扱う。

## テスト安全条件

- 基礎テストは実行した版ごとに記録する。Writer Cockpit の bridge candidate `e059e4b` の対象試験は18件。
- 保存操作を含むEditMode / PlayModeはテストごとに一意の一時フォルダを使う。通常の `Application.persistentDataPath` と分離する。
- External Script Editorのfile / line jump、Writer CockpitのApply / Play / Last Action、bridge Exportの操作感はinteractive人間環境レビュー待ち。
- direct Unity WebはWeb Build Support、有効なpublic gameplay scene、TitleSceneからのnavigationが揃うまでblocked。

## 生成物

- `.mkdocs-view/`, `.mkdocs-site/`, `Library/`, `Logs/`, `Temp/`はignored local output。
- 検証ログ、test XML、generated preview JSON、package cacheは再現補助であり、秘密情報を含めず、必要な結果だけを正本へ転記する。
- Sitesのcredential、token、Owner識別子、期限付きURLは保存しない。

## 取り込んだ能力

| 領域 | 最新状態 | workflow / decision への効果 |
|---|---|---|
| Writer Cockpit | 74 Node検索、source path / line、diagnostic drilldown、External Script Editorへのfail-closed jump | Yarnのエラー箇所から修正対象へ戻る導線を一画面に集約 |
| Validator | runtime command handlerとCharacterProfileをregistry化。active Yarnは`errors=0 / warnings=0 / info=3` | 既知command / characterの偽陽性を除き、作者が実診断へ集中できる |
| Sites authoring bridge | review branch `origin/codex/sites-authoring-bridge-v1@e059e4b`で、選択NodeからPackage v1をexportし、fixture/generated previewを切り替える候補を実装 | Yarn→portable static previewをmain統合前に比較できる |
| Bridge検証 | Unity compile、対象Editor 18/18、Writer Cockpit直通表示、fixture/generatedのHTTP・browser accessを確認済み | candidateの技術的到達性と人間の作者UX判断を分離 |
| Sites demo | tracked static fixtureとvalidator、Owner-only Version 1 deploymentを維持 | direct Unity Web blockerと分離して軽量UXをprivate reviewできる |

## 開発可能性

| 経路 | 現在の判断 | 残る確認 |
|---|---|---|
| Git | 既存のチャット試遊は `main`、読書・ゲームブック・モデル/前提連携・配布Player対応は `adventure-reader`。`adventure-reader` は NarrativeGen SDK `f5a5ef5` へ追従済み | 作者による表示の受入と main への取り込み |
| Unity / C# | `adventure-reader` を Unity 6000.4.9f1で EditMode 92/92、PlayMode 16/16（`blue-selvedge` 6手＋手帳3件＋結末および `wave3b-sample-premise.json` 結末到達を含む）。タイトルから日記・分岐・変数連携・FoundPhoneのチャットとセーブを確認。1200×800と390×844で実画面・場面フェードを確認 | 作者による再現度の受入、モバイル実機、FoundPhone の M1/M2 全体 |
| Windows x64 | 通常のBuild Settingsから作成した `Adventure.exe`（667,648 bytes、`f5a5ef5` 追従後ビルド成功・エラー0）を生成済み。作品一覧から「藍布の耳」「【仮検証】分銅の噂」「リンクと変数の見本」を選択可能 | 更新後 `Adventure.exe` の対話実機目視、他端末での動作、公開配布 |
| Writer Cockpit | main navigationは14/14、bridge candidateは18/18 | candidateのExport操作とApply / Play / Last Actionの人間受入 |
| 基礎回帰 | スロット書込・削除をテスト専用フォルダに隔離。既存セーブ EditMode 8件、通常チャット PlayMode 4件が通過 | 対象外の基礎テストと章遷移の状態同値 |
| Sites static package | fixture validator、両分岐、responsive / accessibility smokeを確認済み | hosted本文はOwner sign-in後review待ち |
| Docs | 開始差分で削除参照0、`git diff --check`、MkDocs strict build pass | 最新事実統合後の再実行 |

## 残る不確実性

- bridge candidateはreview-readyだがmain未統合。人間の作者UX受入とmain統合判断は別ゲートであり、このスライスでは代行しない。
- External Script Editorが設定された人間環境で、Nodeとdiagnosticの実file / line jumpは未受入。
- Writer CockpitのApply / Play / Last ActionとExport操作の人間受入は未完了。
- FoundPhone の全型スレッド・章遷移の実機確認、全作品共通の途中再開は残る。
- SitesはOwner-onlyのまま。hosted本文、network、両分岐、keyboard、320–430pxはOwner sign-in後の判定が必要。public/shared accessとcustom domainは未承認。
- direct Unity WebはWeb Build Support、有効なpublic gameplay scene、TitleSceneからの公開導線が揃うまでblocked。
