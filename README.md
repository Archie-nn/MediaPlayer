# 簡易影片播放器 (C# Media Player)1133334楊恩奇
這是一個基於 C# WinForms 開發的影片播放應用程式，透過調用 Windows 內建的 ActiveX 核心 (wmp.dll)，實作了影片載入、播放、暫停與停止等基礎功能。

# 核心功能多格式支援：
支援 MP4, WMV, AVI 等主流影片格式。
檔案瀏覽系統：內建 OpenFileDialog 過濾器，方便使用者快速篩選影片檔案。

# 播放控制： 
- 播放 (Play)：啟動或繼續影片。
- 暫停 (Pause)：定格目前畫面。
- 停止 (Stop)：停止播放並將進度條歸零。

# 技術實作細節
1. 核心元件本專案使用了 AxWMPLib.AxWindowsMediaPlayer 元件。這是一個 COM 元件，需要透過 Visual Studio 的工具箱「選擇項目」功能加入。
   
2. 檔案過濾機制程式碼中定義了詳細的檔案過濾器，確保使用者選取正確的副檔名：
   ofd.Filter = "WMV files (*.wmv)|*.wmv|MP4 files(*.mp4)|*.mp4|AVI files(*.avi)|*.avi|All files(*.*)|*.*";

3. 媒體控制指令透過 wmpVideo.Ctlcontrols 接口，可以直接控制底層播放引擎：載入影片：wmpVideo.URL = ofd.FileName;控制指令：.play(), .pause(), .stop()

# 控制項配置說明

| 控制項ID | 動作功能 |
|-----------|-----------------|
| wmpVideo | 影片顯示區域 (Windows Media Player 控制項) |
| button1開啟檔案 | 選擇影片並預載入 (預設先停止播放)|
| button2播放 | 開始播放目前載入的媒體 |
| button3暫停 | 暫時停止播放 |
| button4停止 | 結束播放並重置進度 |

# 快速開始環境設定：
使用 Visual Studio 打開專案。若工具箱沒看到播放器，請右鍵點擊工具箱 -> 「選擇項目」 -> 「COM 元件」 -> 勾選 Windows Media Player。
編譯執行：按下 F5 編譯專案。點擊「按鈕 1」選取一部影片（如 test.mp4）。使用下方的播放鍵進行控制。

# 開發注意事項COM 元件依賴：
執行此程式的電腦必須安裝有 Windows Media Player。
執行平台：由於使用了 ActiveX 元件，專案編譯目標建議設定為 x86 或 Any CPU（並取消勾選「偏好 32 位元」視具體環境而定），以確保 COM 元件能正常載入

## Screenshots

![screenshot](./Player.png)
