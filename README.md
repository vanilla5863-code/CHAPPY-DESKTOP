# CHAPPY NAME COLOR

Windows 11向けデスクトップアイコン文字色変更ツール / Desktop icon text color picker for Windows 11.

**v1.0.6 · 2026-12-16 · CHAPPY LAB**

## ⬇️ 最新版のダウンロードはこちら

[![最新版を無料ダウンロード](assets/download-button-bilingual.svg)](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases/download/v1.0.6/CHAPPY_NAME_COLOR_v1.0.6_Windows.zip)

**[こちらからダウンロード（無料）](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases/download/v1.0.6/CHAPPY_NAME_COLOR_v1.0.6_Windows.zip)**

Windows 11 · 正式版 v1.0.6 · ZIP

上の緑色のボタンをクリックすると、ダウンロードが始まります。

---

[![Downloads](https://img.shields.io/github/downloads/vanilla5863-code/CHAPPY-NAME-COLOR/total?label=Downloads)](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases) [![Version](https://img.shields.io/github/v/release/vanilla5863-code/CHAPPY-NAME-COLOR)](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases/latest) ![OS](https://img.shields.io/badge/OS-Windows%2011-0078d4) ![Price](https://img.shields.io/badge/Price-FREE-4c1)

[更新履歴 / Releases](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases)

## 日本語

- カラーピッカーや6桁の色コードでアイコン名の文字色を変更。
- 色をリアルタイムに反映し、保存した色は次回ツール起動時に適用。
- ちらつきを抑えた色選択画面。タスクトレイ表示なし。保存色の自動維持は任意（初期OFF）。ONの場合、軽量なバックグラウンドプロセスが動作します。
- Windows 11（x64環境で動作確認済み）。.NET Framework 4.xのWindowsデスクトップ環境が必要。ほかの環境は未検証。

### 使い方

1. ZIPを解凍し、任意のフォルダーに保管してください。
2. `CHAPPY_NAME_COLOR.exe` をダブルクリックしてください。管理者権限・PowerShell・インストーラーは不要です。必要ならEXEへのショートカットをデスクトップに作成してください。
3. 好きな色を選び、「保存」を押してください。閉じるボタンで終了できます。
4. デスクトップ更新や画面切り替え後も保存色を維持するには「保存色を自動維持（Windows起動時も）」にチェックを入れてください。
5. 文字色が反映されない場合は「パフォーマンス オプションを開く」から、視覚効果の「デスクトップのアイコン名に影を付ける」をOFFにしてください。文字の影と任意の色は併用できません。

### アップデート

設定画面の「アップデートの確認」を押してください。
新版が公開されている場合は、確認後に自動更新できます。
ダウンロード・SHA256照合・EXEのバックアップ・入れ替え・再起動を自動で行います。

- EXEは書き込み可能なフォルダーに保管してください。
- EXEの名前は CHAPPY_NAME_COLOR.exe のままにしてください。
- 更新前に必要な色を保存してください。
- 更新前のEXEは同じフォルダー内の CHAPPY_NAME_COLOR.backups に直近3世代保存されます。
- 更新失敗時には旧版への復元を試みます。
- SHA256による整合性確認を行いますが、独立したコード署名による発行者確認はありません。

### アンインストール

設定画面の「アンインストール」を押し、確認画面で「はい」を選択します。
本体、自動起動登録、保存色、関連ログ、更新バックアップ、対象のデスクトップショートカットを削除します。
説明書、無関係なファイル、開発用の成功版は残ります。別のバージョンが自動維持に登録されている場合は先に解除してください。
削除後はデスクトップを更新し、必要に応じて文字の影を手動で戻してください。Windows PowerShellが必要です。

### 注意事項

- 自動維持ONの場合、約1秒ごとに文字色を確認し、保存色と異なる場合だけ復元します。色選択画面の表示中は監視を一時停止します。Windowsのスタートアップ設定で無効にされている場合はログイン時に実行されません。EXEを移動・削除・旧版へ戻す前には自動維持をOFFにしてください。
- 「元の色に戻す」はツール起動時の色に戻します。保存値も変更する場合はその後「保存」を押してください。自動維持ONで保存しなかった場合は、終了後に保存色へ戻ります。
- 設定とログは `%LOCALAPPDATA%\CHAPPY DESKTOP` に保存します。終了時に診断ログをクリップボードへコピーする機能があります。
- 未署名のEXEではWindows SmartScreenなどが警告・ブロックする場合があります。保護機能を無効化しないでください。配布元とSHA256を確認してください。
- 使用をやめる場合は自動適用をOFFにしてからアプリを終了し、必要に応じて標準の視覚効果設定に戻してから、解凍したフォルダーや自分で作ったショートカットを削除してください。設定・ログは別途残ります。

## English

Change the text color of Windows desktop icons with a color picker or a six-digit HEX color. Colors are previewed live and saved colors are reapplied the next time the tool starts. No tray icon. Optional continuous saved-color maintenance, including Windows sign-in (off by default).

Extract the ZIP and run `CHAPPY_NAME_COLOR.exe`. No installer, administrator privileges or PowerShell required. Tested on Windows 11 x64; other environments are untested. Requires the Windows .NET Framework 4.x desktop environment.

**Important:** Disable “Use drop shadows for icon labels on the desktop” in Performance Options if the color does not change. Custom text colors and icon text shadows cannot be used together. Enable automatic color maintenance to restore the saved color after desktop refreshes and display changes. An optional background process checks approximately once per second and only writes the color if needed. Monitoring pauses while the picker is open. Uncheck before moving/deleting the executable or rolling back. Windows startup settings can disable automatic launch at sign-in. Settings and logs are stored under `%LOCALAPPDATA%\CHAPPY DESKTOP`. A diagnostic log is copied to the clipboard on exit. An unsigned executable may trigger security warnings; do not disable Windows security protections. Verify the publisher/source and SHA256 before use.

### Updates

Click the update-check button in the settings window.
When a newer stable release is available, confirm installation.
The updater downloads and verifies SHA256, backs up the previous executable, replaces it and restarts the application.

Keep the original executable filename in a writable folder.
Save the selected color before updating.
The last three executable backups are retained.
Rollback is attempted if updating fails.
Checksums verify integrity, not independent code signing.

### Uninstall

Click Uninstall in the settings window and confirm. This removes the application EXE, startup registration, saved color, related logs, update backups and desktop shortcuts targeting the EXE. Documentation, unrelated files and development builds are preserved. Disable maintenance for other registered versions first. Refresh the desktop and restore label shadows manually if desired. Windows PowerShell is required.

## 不具合報告 / Bug reports

[Issues](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/issues) にWindowsのバージョン、再現手順を記載してください。スクリーンショットやログから個人情報を除いてください。


## License / 利用規約
[Software License Agreement](LICENSE.md)
