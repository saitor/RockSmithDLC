# Lick_Tapping

Tapping 練習樂句，F5 → G5 → A5 走向，128 BPM。

## 素材

原始素材放在 `source/`（已 gitignore，僅本地）：

- `Lick_Tapping.gp` / `.gp5` — Guitar Pro 譜（手動製作）
- `Lick_Tapping.mp3` — 音訊
- `Lick_Tapping.jpg` — 原始手寫/參考譜截圖
- `Lick_Tapping#1.png` — Guitar Pro 截圖

## 進度

- [x] EOF 對譜 / 製作音符圖譜 (`.eof`)（GP5 匯入 + 手動補上推弦/顫音/點弦效果）
- [x] 調弦設定（Standard）
- [x] 匯出 RS2014 arrangement XML
- [x] RocksmithToolkitGUI 封裝 `.psarc`
- [x] 遊戲內測試

## 備註

- 封面圖沿用個人 lick 系列識別圖（`cover_512.jpg`）
- Artist/Album 標示為 `Practice` / `Licks`，Version 1
- 只有 17 個音符、長度約 6~7 秒，封裝時因為太短觸發過 Showlights 產生的 bug，勾選 `Default Showlights` 解決（詳見 [Tools/CDLC-Workflow-Guide.md](../../Tools/CDLC-Workflow-Guide.md)）
- 段落：原本切 4 個 `riff`，因為太短導致 DDC 難度分級過少、遊戲內 Riff Repeater 調難度會崩潰，已改成 2 個 `riff` + 2 個 `noguitar`，效果**待實測確認**（詳見工作流程文件的第 10 點已知問題）
