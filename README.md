# desktop_clock

Windows 用の時計アプリです。開発時は `dev` を取得し、Visual Studio の「.NET デスクトップ開発」ワークロードと .NET Framework 4.8 の開発者パックを用意します。

## ビルドと手動確認

リポジトリのルートにある `desktop_clock.sln` を Visual Studio で開きます。Release の実行ファイルを生成する場合は、Visual Studio の開発者 PowerShell を開き、リポジトリのルートから `.csproj` を指定してビルドします。現行の `.sln` では Release の指定が Debug に割り当てられています。

```powershell
msbuild .\desktop_clock\desktop_clock.csproj /t:Build /p:Configuration=Release
```

確認用に `desktop_clock\bin\Release\desktop_clock.exe` を起動し、時計表示、ウィンドウの移動、透過、Alt+Tab の一覧への表示を確認します。終了には起動したウィンドウにフォーカスして `Alt+F4` を使います。ビルド結果と Visual Studio のローカル設定は `dev` の Git 管理対象外です。

[開発ルール](AGENTS.md) · [確認状況](TASKS.md)
