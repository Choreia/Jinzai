# Choreia 人財

職業紹介・人材派遣（M2Labo 人財部）の取引先／案件／候補者／マッチング管理。

**本番:** https://choreia.github.io/Jinzai/

## 構成
[Choreia Flow](https://github.com/Choreia/Flow) と同一アーキテクチャ。

| 要素 | 技術 |
|------|------|
| フロントエンド | 単一 HTML SPA（ビルド不要） |
| 認証 | Google OAuth 2.0（組織ドメイン限定・フリーメール排除） |
| データ保存 | Google Sheets API v4（初回セットアップで自動作成） |
| 面接 | Google Calendar API（Meet自動発行・sendUpdates=all） |
| 面接要約 | Gemini「メモを作成」のドキュメントをカレンダー添付から自動取り込み |
| CV取り込み | Gemini API（gemini-3.5-flash-lite、予備 gemini-3.6-flash）でPDF/画像/Word/Excelの履歴書から項目+職歴を抽出→確認画面→保存。原本はDrive「Choreia人財_履歴書」 |
| ホスティング | GitHub Pages |

## シート構成（初回セットアップで自動作成）
取引先 / 案件 / 候補者 / 選考 / 書類 / 機微 / 職歴 の7シート（旧スプレッドシートには起動時に職歴シート・不足列を自動追加）。
ID体系: CL- / JOB- / CAN- / APP- / DOC- / WK-(職歴)（「人材ビジネス案件管理案」2026-08-05 準拠）。

## 機微情報
- パスポート番号・面談評価は「機微」シートに分離。config の `sensitiveViewers` に載っているメールのみ画面表示・編集可
- **マイナンバーは扱わない設計**（入力欄なし）

## Gemini面接メモの自動取り込み
面接イベント終了後、カレンダーイベントの添付から Gemini 生成ドキュメント（タイトルに Gemini/メモ/Notes）を探し、text/plain でエクスポートして選考レコードに保存。会議で「メモを作成」をONにしておくこと（Workspace の Gemini 機能が必要）。

## 設定ファイル
`choreia-jinzai-config.json`（選択した共有ドライブフォルダに保存）: domain / admins / sensitiveViewers / spreadsheetId / geminiApiKey（⚙設定で管理者が登録。CV取り込みに必須）/ photoFolderId / cvFolderId

## CV（履歴書）取り込み
候補者タブ「📄 CVから登録」/ 詳細「📄 CVで更新」。PDF・画像はGeminiへ直接、Word等はDriveでGoogleドキュメントに変換→text/plainエクスポート→変換ファイル削除。ExcelはGoogleスプレッドシートに変換→PDFエクスポート（全シート）→Geminiへ→変換ファイル削除。抽出JSON=name/kana/nameEn/birth/nationality/phone/email/jobPref/locationPref/jlpt/exam/skills/works[]。プロンプトでパスポート番号等の番号は除外。保存前に必ず確認画面を経由する。職歴は「職歴」シートに会社ごと1行（WK-ID）、削除はdeleteDimension。
