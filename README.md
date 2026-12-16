# CHAPPY NAME COLOR

Windows 11向けデスクトップアイコン文字色変更ツール / Desktop icon text color picker for Windows 11.

**v1.0.3 · 2026-12-16 · CHAPPY LAB**

## ⬇️ 最新版のダウンロードはこちら

[![最新版を無料ダウンロード](assets/download-button-bilingual.svg)](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases/download/v1.0.3/CHAPPY_NAME_COLOR_v1.0.3_Windows.zip)

**[こちらからダウンロード（無料）](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases/download/v1.0.3/CHAPPY_NAME_COLOR_v1.0.3_Windows.zip)**

Windows 11 · 正式版 v1.0.3 · ZIP

上の緑色のボタンをクリックすると、ダウンロードが始まります。

---

[![Downloads](https://img.shields.io/github/downloads/vanilla5863-code/CHAPPY-NAME-COLOR/total?label=Downloads)](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases) [![Version](https://img.shields.io/github/v/release/vanilla5863-code/CHAPPY-NAME-COLOR)](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases/latest) ![OS](https://img.shields.io/badge/OS-Windows%2011-0078d4) ![Price](https://img.shields.io/badge/Price-FREE-4c1)

[更新履歴 / Releases](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/releases)

## 日本語

- カラーピッカーや6桁の色コードでアイコン名の文字色を変更。
- 色をリアルタイムに反映し、保存した色は次回ツール起動時に適用。
- ちらつきを抑えた色選択画面。タスクトレイ常駐なし。Windowsログイン時の保存色自動適用は任意（初期OFF）。
- Windows 11（x64環境で動作確認済み）。.NET Framework 4.xのWindowsデスクトップ環境が必要。ほかの環境は未検証。

### 使い方

1. ZIPを解凍し、任意のフォルダーに保管してください。
2. `CHAPPY_NAME_COLOR.exe` をダブルクリックしてください。管理者権限・PowerShell・インストーラーは不要です。必要ならEXEへのショートカットをデスクトップに作成してください。
3. 好きな色を選び、「保存」を押してください。閉じるボタンで終了できます。
4. 再起動後も保存色を使うには「Windows起動時に保存色を適用」にチェックを入れてください。ログイン時に色のみ適用し、終了します。
5. 文字色が反映されない場合は「パフォーマンス オプションを開く」から、視覚効果の「デスクトップのアイコン名に影を付ける」をOFFにしてください。文字の影と任意の色は併用できません。

### 注意事項

- 自動適用ONの場合、現在のユーザーのWindowsスタートアップにEXEを登録し、ログイン後に保存色を適用して終了します（デスクトップ準備待ちで最大約1分）。OFFで登録を解除します。Windowsのスタートアップ設定で無効にされている場合は実行されません。ログイン中のExplorer再起動には追従しません。EXEを移動・削除・旧版へ戻す前には自動適用をOFFにし、移動後に必要なら再度ONにしてください。
- 「元の色に戻す」はツール起動時の色に戻します。保存値も変更する場合はその後「保存」を押してください。
- 設定とログは `%LOCALAPPDATA%\CHAPPY DESKTOP` に保存します。終了時に診断ログをクリップボードへコピーする機能があります。
- 未署名のEXEではWindows SmartScreenなどが警告・ブロックする場合があります。保護機能を無効化しないでください。配布元とSHA256を確認してください。
- 使用をやめる場合は自動適用をOFFにしてからアプリを終了し、必要に応じて標準の視覚効果設定に戻してから、解凍したフォルダーや自分で作ったショートカットを削除してください。設定・ログは別途残ります。

## English

Change the text color of Windows desktop icons with a color picker or a six-digit HEX color. Colors are previewed live and saved colors are reapplied the next time the tool starts. No tray resident process. Optional one-shot color restoration at Windows sign-in (off by default).

Extract the ZIP and run `CHAPPY_NAME_COLOR.exe`. No installer, administrator privileges or PowerShell required. Tested on Windows 11 x64; other environments are untested. Requires the Windows .NET Framework 4.x desktop environment.

**Important:** Disable “Use drop shadows for icon labels on the desktop” in Performance Options if the color does not change. Custom text colors and icon text shadows cannot be used together. Enable the Windows startup checkbox to restore the saved color at sign-in and exit automatically. It registers the current executable in the current user startup list; uncheck before moving/deleting it or rolling back. Windows startup settings can disable the entry. Explorer restarts during a session are not monitored. Reopen the tool if needed. Settings and logs are stored under `%LOCALAPPDATA%\CHAPPY DESKTOP`. A diagnostic log is copied to the clipboard on exit. An unsigned executable may trigger security warnings; do not disable Windows security protections. Verify the publisher/source and SHA256 before use.

## 不具合報告 / Bug reports

[Issues](https://github.com/vanilla5863-code/CHAPPY-NAME-COLOR/issues) にWindowsのバージョン、再現手順を記載してください。スクリーンショットやログから個人情報を除いてください。


## License / 利用規約
[Software License Agreement](LICENSE.md)
