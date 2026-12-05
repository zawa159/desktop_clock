# desktop_clock の開発ルール

作業前に [TASKS.md](TASKS.md) と [README.md](README.md) を読む。[AddonPrograms 共通ルール](../../Addon_GoogleChorome/AddonPrograms/AGENTS.md) がある場合は併せて確認する。メインPCとサブPCのどちらでも開発し、`origin/dev` と個別の `TASKS.md` を使って引き継ぐ。

## Git と PC 間の引き継ぎ

1. `git fetch origin`、`git status --short --branch`、`git diff`、`git diff --cached` で作業ブランチ、未コミット変更、未追跡ファイルを確認する。`git rev-list --left-right --count dev...origin/dev` で先行・遅れを確認する。
2. `dev` が遅れているだけで既存の変更を保全できる場合は、`dev` 上で `git merge --ff-only origin/dev` を実行する。分岐や競合があれば状況を報告する。
3. 実装とテスト結果を確認し、実機確認と区別して `TASKS.md` を更新する。必要に応じて `AGENTS.md` と `README.md` を更新する。未完了を引き継ぐときは、安全な範囲を選び、未完了の状態、確認済みの範囲、残作業、再開手順を記録する。
4. 対象ファイルとステージ差分を確認して日本語の件名で `dev` にコミットし、`git push origin dev` を実行する。個別承認は不要。push 不要・禁止の個別指示があれば優先する。push 後に `git fetch origin` と `git rev-list --left-right --count dev...origin/dev` で両方向 0 件を確認し、コミット ID、版、テスト、残課題を報告する。
5. 安定版への反映はユーザーの実機確認と明示承認後に行う。強制 push、履歴の書き換え、`reset --hard`、`git clean` は禁止する。

本体、実行に必要な資産と依存関係の定義、テスト、開発文書は `dev` で管理する。未追跡ファイルの内容を確認し、必要なものだけを個別に追加する。ビルド成果物、PC固有設定、環境変数の実値、ログ、認証情報、一時ファイル、配布用 ZIP は Git の対象外とする。

## 検証

Visual Studio の開発者 PowerShell から [README.md](README.md) の Release ビルドを実行する。手動での起動・終了は README の手順に従う。
