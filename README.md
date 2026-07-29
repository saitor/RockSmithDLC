# RockSmithDLC

🎸 個人 Rocksmith 2014 自製 DLC 編輯專案庫，使用 **EOF (Editor on Fire)** + **RocksmithToolkitGUI** 工作流程，將吉他譜 / 曲目轉換成可在 Rocksmith 2014 遊玩的自製 DLC。

## 📁 資料夾結構

```
RockSmithDLC/
├── Projects/           # 每首歌一個子資料夾，存放 EOF 專案 & Toolkit 專案檔（有版控）
│   └── <SongName>/
│       ├── README.md   # 該曲目的備註（調弦、段落、已知問題等）
│       ├── *.eof        # EOF 專案檔
│       └── source/      # 原始素材 (mp3/pdf/gp/gp5)：僅本地保存，已在 .gitignore 排除
├── Tools/               # 工具安裝說明與下載連結（不放工具本體）
├── Output/              # 打包完成的 .psarc（已在 .gitignore 排除）
└── .gitignore
```

## 🛠️ 工作流程

1. **準備素材**：把原曲 MP3、吉他譜（Guitar Pro / PDF）放進 `Projects/<SongName>/source/`
2. **EOF 製譜**：用 EOF 開啟 MP3，對照譜面製作音符圖譜，存成 `.eof` 專案（Quick Save 會自動匯出 Rocksmith XML）
3. **封面圖處理**：裁切成 512x512 正方形
4. **RocksmithToolkitGUI 封裝**：匯入 XML、設定歌曲資訊、封面圖、音訊轉檔（wem），打包成 `.psarc`
5. **測試**：將 `.psarc` 放入 Rocksmith 2014 DLC 資料夾測試遊玩

📖 **完整詳細步驟（含所有踩過的坑）看這份：[Tools/CDLC-Workflow-Guide.md](Tools/CDLC-Workflow-Guide.md)**

## ⚠️ 版權注意事項

本專案僅存放**自製的譜面工作檔案**（`.eof`、arrangement XML 等衍生內容）。
原曲音訊 (mp3/wem)、購買的樂譜 (PDF/Guitar Pro)、以及封裝好的 DLC (`.psarc`) 皆屬於受版權保護或體積過大的內容，**僅保留在本機、不會提交進 Git 版控**，詳見 `.gitignore`。

## 🔧 使用工具

- [EOF (Editor on Fire)](https://ignition4.customsforge.com/eof) — 音符圖譜編輯器
- [RocksmithToolkitGUI](https://github.com/rscustom/rocksmith-custom-song-toolkit) — DLC 封裝工具
- [Audiokinetic Wwise 2013.2.x](https://ignition4.customsforge.com/tools/wwise) — 音訊轉檔（RocksmithToolkitGUI 必要相依套件，**限定此舊版**）
