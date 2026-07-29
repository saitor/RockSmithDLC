# Tools

這裡不存放工具本體，只記錄下載連結與安裝設定，避免把第三方執行檔提交進版控。

## EOF (Editor on Fire)

- 用途：製作音符圖譜 (note chart)，支援匯出 Rocksmith 2014 arrangement
- 原始碼：https://github.com/raynebc/editor-on-fire
- 官方下載頁（Windows/Mac 執行檔）：https://ignition4.customsforge.com/eof
  - Windows 版是「release candidate + hotfix」兩包，先解壓縮 RC 版到**非** `Program Files` 的可寫入資料夾，再把 hotfix 解壓縮進同一資料夾覆蓋
- 社群支援論壇：https://customsforge.com/forum/54-editor-on-fire/

## RocksmithToolkitGUI

- 用途：將 EOF 匯出的 XML、音訊、封面圖打包成 Rocksmith 2014 可讀取的 `.psarc` DLC
- 下載：https://github.com/rscustom/rocksmith-custom-song-toolkit/releases

## 安裝完成後

建議在本機記下安裝路徑（例如 `D:\Tools\EOF`、`D:\Tools\RocksmithToolkitGUI`），並確認：

- EOF 已設定好 Rocksmith 2014 的匯出選項
- RocksmithToolkitGUI 已設定好 Rocksmith 2014 遊戲安裝路徑，方便直接測試 DLC
