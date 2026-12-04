# UnityChatNovelGame 再開先

会話ログなしで再開するための状態文書。
作品の追加手順・試遊手順・取り込んだ能力は [docs/HANDOFF.md](docs/HANDOFF.md)、環境・検証条件は [docs/runtime-state.md](docs/runtime-state.md)、監修判断は [docs/SUPERVISOR_REPORT.md](docs/SUPERVISOR_REPORT.md)。

## 目標と完成条件

WritingPage の作品と NarrativeGen の物語を一つの Unity アドベンチャーで読み・遊べるようにし、FoundPhone 本編を M1〜M3（スレッド全型・セーブの状態同値・alpha判定）まで進める。
詳細は [docs/project-context.md](docs/project-context.md)。

## 現在地

- 対象: `adventure-reader` @ `9da5f2c`（NarrativeGen SDK `f5a5ef5`、Wave 3B 前提の再生まで）。
- 通常入口: Unity 6000.4.9f1 で `TitleScene` を Play。配布は `Builds\Windows\Adventure.exe`（エラー0）。
- 到達点: EditMode 92/92、PlayMode 16/16。日記・聞き込み4作、ゲームブック分岐、「藍布の耳」6選択、Wave 3B 4人前提の結末到達。
- bridge candidate `origin/codex/sites-authoring-bridge-v1@e059e4b` は Editor試験18/18、main 未統合。
- Sites は Version 1 を Owner-only で配備。hosted 本文の確認は Owner sign-in 待ち。

## 判断待ち

| ID | 問い | 選択肢 | 選ぶと変わること | 止まっている作業 | Recordinator Q |
|---|---|---|---|---|---|
| U1 | bridge candidate `e059e4b` の作者UXを受け入れ、main へ統合するか | 受け入れて統合／受入のみ／直す点を書く／保留 | candidate を main 統合へ進めるか | bridge の main 統合 | `01M8ZG0QGW6BB4FNJR6C356YR9` |
| U2 | `adventure-reader` の表示（再現度）を受け入れ、main へ取り込むか | 受け入れて取り込む／直す点を書く／保留 | 読書・ゲームブック・NarrativeGen 再生が main に入る | `adventure-reader` の main 統合 | `01M8ZG0RVMX3766C795HC48ZGP` |

## 次の一手

- Codex または Claude: M1 スレッド全型（A/B/C・Latent・Branch）を ETK と通常シーンで確認する。終了条件は保存・章遷移に使う状態の確定。
- 本人: U1・U2 に回答する。Sites hosted 本文は Owner sign-in 後に両分岐・keyboard・320–430px を確かめる。
- 本人と別途: SP-023/024 の表示比較（Writer Cockpit full-loop 受入の後）。

## ブロッカー

- direct Unity Web: Web Build Support・公開 gameplay scene・TitleScene からの導線が揃うまで blocked。解消は3条件の整備。
- Package Manager の `path undefined`: `tools/run-unity.ps1` 経由で起動する（子プロセスにだけ `ALLUSERSPROFILE` を渡す）。
- 状態文書の統一が途中: [docs/HANDOFF.md](docs/HANDOFF.md)・[docs/runtime-state.md](docs/runtime-state.md) は `mkdocs.yml`・`docs/spec-index.json`・`tools/generate-doc-nav.ps1` が参照する。一本化には参照の付け替えが要り、持ち主の判断を待つ。

## 引き継ぎ

- 実装commit: `9da5f2c`（SDK `f5a5ef5` 追従と Wave 3B 前提の再生）。HEAD はこの文書を追加したcommit。
- テスト: EditMode 92/92、PlayMode 16/16、Windows x64 Player ビルド成功（2026-12-03）。この文書の追加ではテストを再実行していない。
- 上流: `adventure-reader` を `origin/adventure-reader` へpush後、`git rev-list --left-right --count HEAD...@{u}` が `0 0`。
- 作業ツリー: `Assets/Font/NotoSansJP-Regular SDF.asset` の他担当の未コミット変更を保持（このcommitに含めない）。
