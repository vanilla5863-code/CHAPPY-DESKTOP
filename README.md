# CHAPPY DESKTOP

Windows 11向けデスクトップアイコン文字色変更ツール / Desktop icon text color picker for Windows 11.

**v1.0.0 · 2026-12-16 · CHAPPY LAB**

## ダウンロード / Download

[CHAPPY DESKTOP v1.0.0 (ZIP)](https://github.com/vanilla5863-code/CHAPPY-DESKTOP/releases/download/v1.0.0/CHAPPY_DESKTOP_v1.0.0_Windows.zip)

[更新履歴 / Releases](https://github.com/vanilla5863-code/CHAPPY-DESKTOP/releases)

## 日本語

- カラーピッカーや6桁の色コードでアイコン名の文字色を変更。
- 色をリアルタイムに反映し、保存した色は次回ツール起動時に適用。
- ちらつきを抑えた色選択画面。タスクトレイ常駐・Windows自動起動なし。
- Windows 11（x64環境で動作確認済み）。.NET Framework 4.xのWindowsデスクトップ環境が必要。ほかの環境は未検証。

### 使い方

1. ZIPを解凍し、任意のフォルダーに保管してください。
2. `CHAPPY_DESKTOP.exe` をダブルクリックしてください。管理者権限・PowerShell・インストーラーは不要です。必要ならEXEへのショートカットをデスクトップに作成してください。
3. 好きな色を選び、「保存」を押してください。閉じるボタンで終了できます。
4. 文字色が反映されない場合は「パフォーマンス オプションを開く」から、視覚効果の「デスクトップのアイコン名に影を付ける」をOFFにしてください。文字の影と任意の色は併用できません。

### 注意事項

- WindowsやExplorerの再起動で色が戻る場合があります。必要に応じてツールを再起動してください。常駐による再適用は行いません。
- 「元の色に戻す」はツール起動時の色に戻します。保存値も変更する場合はその後「保存」を押してください。
- 設定とログは `%LOCALAPPDATA%\CHAPPY DESKTOP` に保存します。終了時に診断ログをクリップボードへコピーする機能があります。
- 未署名のEXEではWindows SmartScreenなどが警告・ブロックする場合があります。保護機能を無効化しないでください。配布元とSHA256を確認してください。
- 使用をやめる場合はアプリを終了し、必要に応じて標準の視覚効果設定に戻してから、解凍したフォルダーや自分で作ったショートカットを削除してください。設定・ログは別途残ります。

## English

Change the text color of Windows desktop icons with a color picker or a six-digit HEX color. Colors are previewed live and saved colors are reapplied the next time the tool starts. No tray resident process or Windows autostart.

Extract the ZIP and run `CHAPPY_DESKTOP.exe`. No installer, administrator privileges or PowerShell required. Tested on Windows 11 x64; other environments are untested. Requires the Windows .NET Framework 4.x desktop environment.

**Important:** Disable “Use drop shadows for icon labels on the desktop” in Performance Options if the color does not change. Custom text colors and icon text shadows cannot be used together. Windows or Explorer restarts may reset the color; reopen the tool to reapply it. Settings and logs are stored under `%LOCALAPPDATA%\CHAPPY DESKTOP`. A diagnostic log is copied to the clipboard on exit. An unsigned executable may trigger security warnings; do not disable Windows security protections. Verify the publisher/source and SHA256 before use.

## 不具合報告 / Bug reports

[Issues](https://github.com/vanilla5863-code/CHAPPY-DESKTOP/issues) にWindowsのバージョン、再現手順を記載してください。スクリーンショットやログから個人情報を除いてください。


## License / 利用規約
[Software License Agreement](LICENSE.md)
