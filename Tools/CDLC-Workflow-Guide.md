# Rocksmith 2014 CDLC 製作完整流程

本文件記錄從「一首歌的樂譜/音訊」到「遊戲內可玩的 `.psarc`」的完整實測步驟（以 Fly Me To The Moon 為範例）。

## 前置需求

| 工具 | 版本 | 用途 | 下載 |
|---|---|---|---|
| EOF (Editor on Fire) | 最新版 | 製作音符圖譜 | https://ignition4.customsforge.com/eof |
| RocksmithToolkitGUI | 2.9.2.1+ | 封裝成 `.psarc` | https://github.com/rscustom/rocksmith-custom-song-toolkit/releases |
| Audiokinetic Wwise | **必須是 2013.2.x** | ogg → wem 音訊轉檔 | https://ignition4.customsforge.com/tools/wwise |

⚠️ **Wwise 版本雷區**：RocksmithToolkitGUI 只支援 Wwise 2013.2.x，新版（2021 等）完全不相容，裝了也沒用。安裝完 Wwise 記得**重開機/重啟工具**才會生效。

---

## Part 1：EOF 製作圖譜

### 1. 建立 Pro Guitar 音軌（最容易卡關的一步）

新專案預設是 `PART GUITAR`（Guitar Hero 5鍵音軌），**這種音軌不能匯出 Rocksmith**。必須先切換：

`Song → Track → PART REAL_GUITAR`

切換後 `Import → Guitar Pro`、`Track → Rocksmith` 等選項才會從灰色變可點。

### 2. 開新專案、匯入音訊

`File → New Project`，選擇 mp3/wav。

### 3. 對拍 (Tempo)

用 Tap BPM 或手動抓拍點，讓節奏軌對齊音訊波形。
- 如果音訊本身就是「軟體算圖(Guitar Pro / MuseScore 匯出)算出來的」，理論上跟原始 tempo map 幾乎完全對齊，只需檢查有沒有固定偏移（開頭有無 count-in 空拍），用 `Track → Offset` 校正即可，不需要重新手動打拍。

### 4. 有 Guitar Pro 檔可以直接匯入省事

`File → Import → Guitar Pro`，選 `.gp`/`.gp5` 檔，音符資料會自動建立（仍需對照 mp3 確認時間軸準不準）。

### 5. 設定調弦

`Track → Pro Guitar → Set Tuning`，一般吉他曲多半是 `Standard tuning`（全部 0 半音偏移）。

### 6. 設定編制類型

`Track → Rocksmith → Arrangement type`：
- 第一組選 `Lead` / `Rhythm` / `Bass`（依實際編制）
- 第二組維持 `Normal`（`Bonus`/`Alternate` 是額外版本才用）

### 7. 標記段落 (RS Sections / Phrases)

⚠️ 這步是**手動 GUI 操作，無法自動化**，也不能靠 EOF 內建的 `Track → Rocksmith → Manage RS phrases` 直接新增（那個是用來調整既有 phrase 的難度分級，不是拿來建立新 phrase 的）。

正確做法：
1. 播放頭移到段落起點，**必須停在有音符的拍點上**
2. `Beat → Rocksmith → Place RS Section`（快捷鍵 `Shift + S`）
3. 選一個段落標籤（Intro / Verse / Chorus / Solo / Outro...）
4. **務必勾選「Also add as RS phrase」**
5. `OK`

整首歌重複這個動作，切成合理的段落數（約 5～15 個）。

💡 **不需要手動做多套難度譜**（Easy/Medium/Hard）！Rocksmith 用的是動態難度系統，只要把 Expert（完整）譜面做好，之後 RocksmithToolkitGUI 的 **DDC (Dynamic Difficulty Creator)** 會自動生成漸進難度。跳過 EOF 的 `Thin diff. to match` 這類功能。

### 8. 存檔

`Save` 或 `Quick save (Ctrl+Q)`。

💡 **Quick Save 會自動把 Rocksmith arrangement XML 匯出**到專案資料夾（檔名類似 `PART REAL_GUITAR_RS2.xml`），不需要另外找匯出選項（`File → Export` 選單裡其實沒有 Rocksmith 選項，`F12` 也只是重新開匯入 Guitar Pro 的對話框，容易搞混）。

專案資料夾通常長這樣：
```
guitar.ogg                      # 音訊
notes.eof                       # EOF 專案本體（記得備份/版控這個檔案）
PART REAL_GUITAR_RS2.xml        # Rocksmith arrangement 匯出檔
```

---

## Part 2：封面圖處理

RocksmithToolkitGUI 的 Album Art 需要**正方形圖片**（建議 512x512），支援 `.jpg` `.png` `.gif` `.dds`，工具會自動轉檔，不需要自己轉 dds。

如果原始圖片不是正方形，可以用 PowerShell 快速置中裁切＋縮放：

```powershell
Add-Type -AssemblyName System.Drawing
$img = [System.Drawing.Image]::FromFile("來源圖片路徑")
$side = [Math]::Min($img.Width, $img.Height)
$cropX = [Math]::Floor(($img.Width - $side) / 2)
$cropY = [Math]::Floor(($img.Height - $side) / 2)
$cropRect = New-Object System.Drawing.Rectangle($cropX, $cropY, $side, $side)
$cropped = New-Object System.Drawing.Bitmap($side, $side)
$g = [System.Drawing.Graphics]::FromImage($cropped)
$g.DrawImage($img, (New-Object System.Drawing.Rectangle(0,0,$side,$side)), $cropRect, [System.Drawing.GraphicsUnit]::Pixel)
$g.Dispose()
$final = New-Object System.Drawing.Bitmap(512, 512)
$g2 = [System.Drawing.Graphics]::FromImage($final)
$g2.InterpolationMode = [System.Drawing.Drawing2D.InterpolationMode]::HighQualityBicubic
$g2.DrawImage($cropped, 0, 0, 512, 512)
$g2.Dispose()
$final.Save("輸出路徑.jpg", [System.Drawing.Imaging.ImageFormat]::Jpeg)
```

---

## Part 3：RocksmithToolkitGUI 封裝

打開 `RocksmithToolkitGUI.exe`，`CDLC Creator` 分頁：

### 1. Game Version / Platform
- Game Version 選 `Rocksmith 2014`
- Platform 勾 `PC`

### 2. Song Information（必填欄位）

| 欄位 | 說明 |
|---|---|
| Artist | 演出者或作曲者，看你想怎麼標示 |
| Song Title | 歌名 |
| **Album** | **必填**，沒有特定專輯可填 `Single` 或直接填歌名 |
| Artist Sort / Song Title Sort / Album Sort | 排序用，建議跟對應欄位保持一致（例如 Artist Sort 要跟 Artist 是同一個人，別搞混） |
| **Version** | **必填**，第一次封裝填 `1` |
| **Year** | **必填**，要填合理的西元年份（例如 `2026`），留空或格式不對會噴 `Invalid Year` 錯誤 |
| DLC Key / Package AppID | 通常自動帶好（248750 是 Rocksmith 2014 的 AppID），不用改 |

### 3. Arrangements

點 `Add`，`Browse` 選剛剛 EOF 匯出的 `PART REAL_GUITAR_RS2.xml`，工具會自動讀出 Type / Tuning / Gameplay Path，確認無誤後 `Ok`。

### 4. Files
- **Album Art**：選處理好的正方形圖片
- **音訊**：選 `guitar.ogg`（或 wav），工具會用 Wwise 轉成 wem

### 5. Tones

保持預設的 `Default` 即可，除非要自訂音色。

### 6. Generate

點 `Generate`：
- 若跳出 **「Album is missing」/「Invalid Year」** 之類警告 → 回去補該欄位（Album、Version、**Year** 都是必填，Year 沒填或格式錯會擋在這關）
- 若跳出 **「Could not find Audiokinetic Wwise installation」** → 檢查 `Configuration` 分頁的 `Wwise Path` 有沒有指到 `WwiseCLI.exe`（通常在 `C:\Program Files (x86)\Audiokinetic\Wwise v2013.2.10 build 4884\Authoring\Win32\Release\bin\WwiseCLI.exe`），沒設定或裝完沒重啟都會噴這個
- 若跳出 **「song information has been changed... update Arrangement Identification?」** → 選 **Yes**（降低遊戲內當機風險，新專案選 Yes 沒有壞處）
- 若跳出 **`Index was out of range` / `AdjustShowlights` 相關的錯誤** → 這是 Toolkit 的已知 bug，**歌曲/樂句太短（少於約 10 秒）**時，自動產生 Showlights（燈光秀）的演算法會出錯。解法：勾選 `Arrangements` 清單下方的 **`Default Showlights`** 核取方塊，改用簡化版燈光秀繞過這個 bug

成功後會在專案資料夾產生：
```
<Artist>_<SongTitle>_v<Version>_p.psarc   ← PC 版，這個丟進遊戲
<Artist>_<SongTitle>_v<Version>_m.psarc   ← Mac 版，可忽略
```

---

## Part 4：安裝測試

把 `_p.psarc` 複製到 Rocksmith 2014 的 DLC 資料夾：

```
C:\Program Files (x86)\Steam\steamapps\common\Rocksmith2014\dlc\
```

重啟遊戲（如果已開著），到歌曲列表搜尋歌名即可看到新 DLC。

---

## 常見坑總結

1. **`raynebc/eof` 的 GitHub 連結已失效**，官方下載改到 `ignition4.customsforge.com`
2. **不切換到 `PART REAL_GUITAR` 音軌，Rocksmith 相關功能全部是灰的**
3. **RS phrase 要從 `Beat` 選單新增，不是 `Track` 選單**
4. **不需要手動做多套難度**，DDC 自動處理
5. **Wwise 一定要裝 2013.2.x 舊版**，新版不相容，裝完記得重啟、並在 Toolkit 的 `Configuration` 分頁設定 `Wwise Path`
6. **Album、Version、Year 是封裝時的必填欄位**，忘了填會擋在 Generate 那關
7. **太短的曲子/樂句（< 10 秒）封裝會噴 Showlights 的 Index 錯誤**，勾選 `Default Showlights` 解決
8. **Guitar Pro 匯入不會帶推弦 (bend) / 顫音 (vibrato) 等技巧效果**，只有音高跟搥/勾弦，需要在 EOF `Note → Pro Guitar` 選單手動補（`Ctrl+B` 推弦、`Shift+V` 顫音、`Ctrl+T` 點弦）
9. **EOF 的 Song Folder 如果設定指到 git repo 裡，會把整包工作檔案（wem/wav/xml等）直接生在 repo 資料夾裡**，記得只挑 `.eof`（改個好記的檔名）跟需要的封面圖複製到專案根目錄保留，其餘巢狀工作資料夾用 `.gitignore` 排除，不要整包進版控
10. **超短樂句（幾秒鐘）切太多個 RS section/phrase，會讓 DDC 產生的難度分級數過少（`maxDifficulty` 卡在很低），遊戲內 Riff Repeater 難度滑桿會拉不上去、內容被過度簡化，甚至調滑桿時直接崩潰**
    - 判斷方式：封裝後打開 `PART REAL_GUITAR_RS2.xml`，看 `<phrases>` 裡每個 `phrase` 的 `maxDifficulty` 數值，太低（例如全部卡在 2）就是徵兆
    - 嘗試解法：**減少 RS section/phrase 的數量**，樂句別切太細（例如 7 秒的曲子切 4 段、每段才 2 秒就太密集了）。要移除已標記的段落，可以在該拍點重新 `Shift+S`，選 `No Guitar` 且**不勾** `Also add as RS phrase`，會蓋掉原本的段落
    - ⚠️ 這個「用 No Guitar 蓋掉」的做法**不一定每次都乾淨移除底層 phrase**，實測有時候標記的那個時間點的 phrase iteration 還是留著，要重新匯出 XML 檢查 `<phraseIterations>` 的實際時間點確認
    - **實測記錄**：7 秒的 lick，原本切 4 個 riff phrase 會崩潰；減到 2 個 riff phrase（maxDifficulty 2/2/3）**還是會崩潰**；改成只留 1 個 RS section 之後，又把 4 個 RS section 的版本重新 build 一次拿去測，**這次難易度滑桿卻可以正常拉到 100、也沒有崩潰**
    - ⚠️ **原因目前不明**：同樣是 4 個 RS section 的設定，前後兩次封裝結果不一致（會崩潰 → 不會崩潰）。懷疑可能是遊戲快取、重新 build 時 DDC 算出的分級剛好比較合理、或是舊版殘留檔案干擾等因素，還沒抓到確切的重現條件
    - **備用方案**：如果又遇到崩潰，可以用 DDC 的 **`ddc_dd_remover`** 模型移除動態難度，只留單一 100% 難度版本繞過問題（`DDC` 分頁 → Add 檔案 → Ramp-up model 選 `ddc_dd_remover` → Phrase length 設大一點例如 `40` → 按 `Remove DD`，會產生 `_NDD_` 結尾的新檔）
    - 目前結論：**根因未定**，太短的練習樂句如果遇到難度滑桿崩潰，可以先試「減少/合併 RS section 數量」，不行的話用上面的 DDC 移除動態難度當備援
