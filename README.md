# Pixel Taipei Night · 像素台北夜景

Pixel-art Taipei night live wallpaper with Spotify now-playing, weather & Taipei 101 fireworks
像素風台北夜景動態桌布，即時顯示播放中的歌曲，可選天氣與 101 跨年煙火

![screenshot](docs/screenshot.png)

### 🎨 [線上桌布產生器 · Online generator → jassin-chou.github.io/Pixel-Taipei-Night](https://jassin-chou.github.io/Pixel-Taipei-Night/)

不用安裝任何軟體：在網頁上選天氣、101 燈光、招牌文字和煙火，下載符合螢幕解析度的桌布圖片，或下載套用相同設定的動態版。
No install needed: pick the weather, 101 lighting, sign text, and fireworks in your browser, then download a wallpaper image at your screen's resolution, or a live version with the same settings.

**[中文](#中文) · [English](#english)**

---

## 中文

Windows 的像素風台北夜景動態桌布。即時顯示 Spotify 播放中的歌曲與封面，可以自選天氣、開關 101 跨年煙火，101 每天依星期亮不同顏色。支援 [Lively Wallpaper](https://www.rocksdanister.com/lively/)（免費）與 [Wallpaper Engine](https://store.steampowered.com/app/431960/)。

### 特色

- **Now Playing 面板**：歌名、歌手、專輯、封面（像素化處理）、等化器、播放進度；面板主色會跟著封面變色
- **天氣自選**：晴朗、多雲、毛毛雨、下雨、大雨、雷雨（會打雷閃光）、起霧，切換時平順過渡
- **101 煙火**：從 101 各節側面噴出火花，搭配空中的圓形、環形、垂柳、閃爍煙火；有音樂時會跟著低音加發。可以選跨年夜自動施放（含最後 10 秒倒數與新年快樂）、一直放，或關閉
- **台北 101**：燈光照星期幾變色（一紅、二橙、三黃、四綠、五藍、六靛、日紫），也可以改成跟隨歌曲封面顏色
- **城市細節**：高架捷運、機車車流與黃色計程車、夜市燈籠、霓虹與燈箱招牌、屋頂水塔與鐵皮屋、撐傘的路人、濕馬路倒影、偶爾飛過的飛機
- **屋頂 LED 看板**跑馬燈顯示目前歌名，右側看板是跟著音樂跳的音量條
- 像素時鐘、中文字型使用台灣開源像素字型「俐方體 11 號」

![fireworks](docs/fireworks.png)
<sub>跨年煙火與新年快樂畫面 · New Year fireworks</sub>

![weather](docs/weather.png)
<sub>左上：晴朗　右上：毛毛雨　左下：雷雨（閃電瞬間）　右下：起霧 · clear / drizzle / storm / fog</sub>

### 兩種用法

| | 靜態桌布 | 動態桌布 |
|---|---|---|
| 取得方式 | [網頁產生器](https://jassin-chou.github.io/Pixel-Taipei-Night/) → 下載 PNG | 網頁產生器 → 下載動態版，或到 [Releases](../../releases/latest) 下載 |
| 需要安裝 | 不用，圖片按右鍵「設為桌面背景」 | Lively Wallpaper 或 Wallpaper Engine |
| 動畫、播放中的歌、時鐘、跨年倒數 | — | ✔ |

網頁產生器可以自訂：城市排列（隨機）、天氣、101 燈光顏色、左側霓虹大招牌（1–4 字）、屋頂 LED 看板文字、煙火、CRT 掃描線、解析度（自動偵測，手機也可以用）。所有圖片都在瀏覽器裡產生，不會上傳。

### 安裝動態版

從網頁產生器下載動態版，或到 [Releases](../../releases/latest) 下載 `TaipeiNight-wallpaper.zip`。

**Lively Wallpaper（推薦，免費）**
1. 從 Microsoft Store 安裝 Lively Wallpaper
2. 把 `TaipeiNight-wallpaper.zip` 直接拖進 Lively 視窗（不用解壓縮）
3. 點選套用，打開 Spotify 放歌就會顯示

**Wallpaper Engine**
1. 解壓縮 zip 到一個新資料夾，例如 `pixel-taipei-night`
2. 把資料夾放進 `Steam\steamapps\common\wallpaper_engine\projects\myprojects\`
3. 重開 Wallpaper Engine 就會出現在桌布清單
4. 如果面板顯示「請在 WE 設定開啟媒體整合」，到 Wallpaper Engine 設定開啟「媒體整合」

> 想先看看效果：用 Chrome 或 Edge 開啟 `wallpaper/index.html?demo`，會用一首假的歌曲預覽。

### 設定

在 Lively 或 Wallpaper Engine 的桌布設定中可以調整：

| 設定 | 選項 |
|---|---|
| 播放面板位置 | 右下 / 左下 / 中下 |
| 天氣 | 晴朗（預設）/ 多雲 / 毛毛雨 / 下雨 / 大雨 / 雷雨 / 起霧 |
| 煙火 | 跨年夜自動（12/31 23:00 – 1/1 01:00，預設）/ 一直放 / 關閉 |
| 101 燈光 | 依星期 / 跟隨歌曲封面顏色 |
| 顯示時鐘、像素化封面、CRT 掃描線 | 開 / 關 |
| FPS 上限（Lively） | 預設 24，越低越省電 |

### 運作原理

桌布本身是一個網頁（`wallpaper/index.html`），畫面以約 480×270 的解析度用 Canvas 即時繪製後放大顯示。Lively／Wallpaper Engine 把它放在桌面圖示後方執行，並把 Windows 媒體控制（SMTC）中的播放資訊與系統音訊頻譜傳給網頁。所以任何有回報給 Windows 的播放器（Spotify、瀏覽器中的 YouTube 等）都會顯示。

### 常見問題

- **面板一直顯示 NO SIGNAL**：確認音樂正在播放，且按鍵盤音量鍵時 Windows 有跳出媒體卡片。用 Wallpaper Engine 的話，請確認有開啟「媒體整合」。
- **Lively 沒有進度條**：Lively 不提供播放進度，這是正常的；Wallpaper Engine 會顯示進度條。
- **跨年倒數準不準**：倒數和煙火都照電腦的系統時間，記得開啟 Windows 的自動校時。
- **覺得吃效能**：把 FPS 調到 15，關閉 CRT 掃描線，並在 Lively 設定中把「使用電池時」設為暫停。

### 隱私

完全不連網：播放資訊只在本機處理，桌布不會向任何伺服器傳送資料。

---

## English

A pixel-art Taipei night live wallpaper for Windows. Shows what's playing on Spotify with album art, lets you pick the weather, sets off Taipei 101 New Year fireworks, and lights up Taipei 101 in its daily color. Works with [Lively Wallpaper](https://www.rocksdanister.com/lively/) (free) and [Wallpaper Engine](https://store.steampowered.com/app/431960/).

### Features

- **Now Playing panel**: title, artist, album, pixelated cover art, equalizer, and progress bar. The panel's accent color follows the album cover.
- **Weather of your choice**: clear, cloudy, drizzle, rain, heavy rain, thunderstorm with lightning, or fog, with smooth transitions.
- **Taipei 101 fireworks**: sparks shoot sideways out of each 101 segment while peony, ring, willow, and crackle shells burst overhead. Extra shells fire on bass hits when music is playing. Choose New Year's Eve (with a 10-second countdown and a Happy New Year message), always on, or off.
- **Taipei 101** changes color by weekday (Mon red, Tue orange, Wed yellow, Thu green, Fri blue, Sat indigo, Sun purple), or can follow the album color instead.
- **City details**: elevated MRT, swarms of scooters and yellow taxis, night-market lanterns, neon and lightbox shop signs, rooftop water tanks and tin shacks, a pedestrian with an umbrella, reflections on wet streets, and the occasional passing plane.
- A **rooftop LED billboard** scrolls the current song title, and a side billboard shows a music-reactive spectrum.
- A pixel clock, with Chinese text set in the open-source Taiwanese pixel font *Cubic 11*.

### Two ways to use it

| | Static wallpaper | Live wallpaper |
|---|---|---|
| Get it | [Online generator](https://jassin-chou.github.io/Pixel-Taipei-Night/) → download PNG | Online generator → download the live version, or grab it from [Releases](../../releases/latest) |
| Requires | Nothing. Right-click the image → *Set as desktop background* | Lively Wallpaper or Wallpaper Engine |
| Animation, now playing, clock, NYE countdown | — | ✔ |

The generator lets you customize the city layout (random), weather, Taipei 101 color, the big neon sign (1–4 characters), the rooftop LED text, fireworks, CRT scanlines, and resolution (auto-detected; phones work too). Everything is rendered in your browser and nothing is uploaded.

### Install the live version

Download the live version from the generator, or get `TaipeiNight-wallpaper.zip` from [Releases](../../releases/latest).

**Lively Wallpaper (recommended, free)**
1. Install Lively Wallpaper from the Microsoft Store.
2. Drag `TaipeiNight-wallpaper.zip` into the Lively window. There's no need to unzip it.
3. Apply it, then play something on Spotify.

**Wallpaper Engine**
1. Unzip into a new folder, e.g. `pixel-taipei-night`.
2. Move the folder to `Steam\steamapps\common\wallpaper_engine\projects\myprojects\`.
3. Restart Wallpaper Engine. The wallpaper appears in your list.
4. If the panel asks you to enable media integration, turn on **Media integration** in Wallpaper Engine's settings.

> Quick preview: open `wallpaper/index.html?demo` in Chrome or Edge to see it with a demo track.

### Settings

| Setting | Options |
|---|---|
| Panel position | bottom-right / bottom-left / bottom-center |
| Weather | Clear (default) / Cloudy / Drizzle / Rain / Heavy rain / Storm / Fog |
| Fireworks | New Year's Eve (Dec 31 23:00 – Jan 1 01:00, default) / Always / Off |
| Taipei 101 lighting | By weekday / Follow album color |
| Clock, pixelated cover, CRT scanlines | on / off |
| FPS cap (Lively) | default 24; lower saves power |

### How it works

The wallpaper is a web page (`wallpaper/index.html`). The scene is drawn on a canvas at about 480×270 and scaled up with nearest-neighbor filtering. Lively or Wallpaper Engine runs the page behind your desktop icons. It also passes in the track info from Windows media controls (SMTC) and the system audio spectrum. Any player that reports to Windows shows up, including Spotify and YouTube in a browser.

### FAQ

- **Panel stays on "NO SIGNAL"**: Make sure something is playing and that the Windows media flyout appears when you press a volume key. On Wallpaper Engine, also make sure media integration is enabled.
- **No progress bar on Lively**: Lively doesn't expose playback position, so this is expected. Wallpaper Engine shows the progress bar.
- **Countdown timing**: The countdown and fireworks follow your PC clock, so keep Windows time sync on.
- **Performance**: Lower the FPS to 15, turn off CRT scanlines, and set Lively to pause on battery.

### Privacy

No network access at all. Track info is processed locally, and the wallpaper sends nothing to any server.

---

## Project structure · 檔案結構

```
index.html                 # 網頁產生器 · web generator (GitHub Pages)
wallpaper/
├─ index.html              # 桌布本體 · the wallpaper (scene, panel, weather, fireworks)
├─ cubic11-font.js         # 內嵌像素字型 · embedded pixel font (base64)
├─ LivelyInfo.json         # Lively 桌布資訊 · Lively metadata
├─ LivelyProperties.json   # Lively 設定選單 · Lively settings
├─ project.json            # Wallpaper Engine 專案與設定 · WE project & settings
├─ preview.jpg / thumbnail.jpg
└─ OFL-Cubic11.txt         # 字型授權 · font license
docs/                      # README 截圖 · screenshots
```

To build the release zip, zip the **contents** of `wallpaper/` so that the files sit at the root of the archive. Lively needs `LivelyInfo.json` at the root.
製作 Release 用的 zip 時，請壓縮 `wallpaper/` 資料夾**裡面的檔案**，讓 `LivelyInfo.json` 位在 zip 的最外層，Lively 才讀得到。

## Credits · 致謝

- Font: [Cubic 11 / 俐方體 11 號](https://github.com/ACh-K/Cubic-11) by ACh-K, [SIL Open Font License 1.1](wallpaper/OFL-Cubic11.txt)
- Built for [Lively Wallpaper](https://github.com/rocksdanister/lively) and [Wallpaper Engine](https://www.wallpaperengine.io/)

## License · 授權

Code: [MIT](LICENSE). The bundled font is licensed separately under the SIL OFL 1.1.
程式碼採 [MIT](LICENSE) 授權；內附字型另依 SIL OFL 1.1 授權。

This is a fan-made project and is not affiliated with Spotify, Taipei 101, Lively Wallpaper, or Wallpaper Engine.
本專案為個人創作，與 Spotify、台北 101、Lively Wallpaper、Wallpaper Engine 皆無關聯。
