# awesome-pwa [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome) ![CI](https://github.com/hemanth/awesome-pwa/actions/workflows/test.yml/badge.svg?branch=master)

> 用於建立漸進式網頁應用程式（Progressive Web Apps，PWA）的實用資源清單

## 什麼是漸進式網頁應用程式（PWA）

> 漸進式網頁應用程式運用現代網頁技術，提供類似原生應用程式的使用者體驗。它運用網頁低門檻的特性，從瀏覽器分頁中的網頁進化為沉浸式的獨立應用程式。

_資料來源：_ [Google Developers - Progressive Web Apps](https://developers.google.com/web/progressive-web-apps/)


## PWA 檢查清單

* HTTPS
* Service Worker
* Web App Manifest
* 響應式設計（Responsive Design）
* 離線支援（Offline Support）

## 目錄

* [應用程式目錄](#應用程式目錄)
* [應用程式](#應用程式)
  * [影音娛樂](#影音娛樂)
  * [商業與理財](#商業與理財)
  * [通訊與社群](#通訊與社群)
  * [開發與設計](#開發與設計)
  * [教育與閱讀](#教育與閱讀)
  * [遊戲與娛樂](#遊戲與娛樂)
  * [健康與生活](#健康與生活)
  * [新聞與資訊](#新聞與資訊)
  * [購物與旅遊](#購物與旅遊)
  * [工具與公用程式](#工具與公用程式)
  * [其他](#其他)
* [教學](#教學)
* [文章](#文章)
  * [入門與簡介](#入門與簡介)
  * [案例研究與實際應用](#案例研究與實際應用)
  * [效能與最佳化](#效能與最佳化)
  * [技術指南與深度解析](#技術指南與深度解析)
* [影片](#影片)
  * [Google I/O](#google-io)
  * [Progressive Web App Summit 2016](#progressive-web-app-summit-2016)
  * [Chrome Dev Summit](#chrome-dev-summit)
  * [其他演講與一般概念](#其他演講與一般概念)
* [工具](#工具)
  * [產生器與 CLI 工具](#產生器與-cli-工具)
  * [Service Worker 函式庫](#service-worker-函式庫)
  * [Webpack 與框架外掛](#webpack-與框架外掛)
  * [測試與稽核](#測試與稽核)
  * [其他實用工具](#其他實用工具)
* [開發套件](#開發套件)
* [課程](#課程)
* [研討會](#研討會)

## 應用程式目錄

* [0data.app](https://0data.app)
* [webappfinder.app](https://webappfinder.app)
* [AppPouch](https://www.apppouch.com) - 多語言 PWA 目錄，可探索、收藏並整理最優質的網頁應用程式與線上工具，支援 9 種語言且可安裝於任何裝置。
* [pwa.directory](https://pwa.directory)
* [webapps.directory](https://webapps.directory)
* [PWAStore](https://pwastore.io) - 經驗證的 PWA 目錄，針對可安裝性、Manifest 品質與 CrUX 效能進行檢查。

## 應用程式


- [Gyeonggi Currency Map](https://gyeonggi-currency-map.web.app) - 互動式 PWA，標示韓國京畿道 31 個城市的地方貨幣特約商店位置。支援即時「營業中」篩選、KakaoTalk 分享與政府開放資料。採用 React + Vite + Leaflet 並託管於 Firebase Hosting。
### 影音娛樂

* [Air Drift](https://airdrift.stream/)：全球約 59,000 個即時網路廣播電台，可透過 3D 地球儀瀏覽。
* [BitMidi](https://bitmidi.com)：聆聽你喜愛的 MIDI 檔案。
* [Clipabay](https://clipabay.com/)：在瀏覽器中執行的影片、音訊、音樂與照片編輯器。無需上傳、免註冊、無浮水印。
* [Foldergram](https://github.com/foldergram/foldergram)：僅限本機使用的資料夾照片與影片相簿，採用類似 Instagram 的瀏覽介面。
* [guitar-tuner](https://aerotwist.com/blog/guitar-tuner/)：Aerotwist 吉他調音器。
* [Joybox](https://joybox.rosano.ca)：影音媒體的釘選板（Pinboard）。
* [Lofimusic.app](https://lofimusic.app/)：線上廣播電台。
* [Music Player PWA](https://akaspanion.github.io/music-app/)：音樂播放器。
* [OmniCam](https://www.omnicamapp.com/)：世界各地的即時串流網路攝影機。
* [Quran Reels](https://quran-reels-tau.vercel.app)：免費的瀏覽器端可蘭經影片製作工具——直式 1080×1920 短影片，內建 47 位誦讀者、8 種影片內翻譯語言、32 種伊斯蘭工具，無浮水印且可離線安裝使用。
* [Remove Audio](https://remove-audio.com)：基於瀏覽器的工具，使用 WebAssembly 與 FFmpeg.wasm 在本機移除任何影片的音軌。無需上傳、免註冊，一次可批次處理最多 20 個片段。
* [SoundCloud](https://soundcloud.com/)：串流與聆聽音樂。
* [Soundslice](https://www.soundslice.com)：建立互動式數位樂譜。
* [Spotify](https://open.spotify.com/)：音樂串流平台。
* [SvenPanel](https://svenpanel.de/)：The Shrine - The Message Is Feierei Alda。
* [The Audio Stuff](https://theaudiostuff.com/)：可安裝的 Hi-Fi 評測網站，提供免費瀏覽器音訊工具：音頻產生器、喇叭與耳機測試、ABX 盲測、EQ 模擬器與耳機功率計算機。
* [VideoTrim.app](https://videotrim.app)：瀏覽器端影片剪輯應用程式。
* [Wave-PD1](https://alexgibson.github.io/wavepad/)：合成器玩具。
* [X Sound](https://korilakkuma.github.io/X-Sound/)：線上鍵盤合成器。
* [Youtube Music](https://music.youtube.com/)：透過 YouTube 串流音樂。
* [72FM](https://72fm.com)：即時廣播播放器，收錄來自 200 多個國家的 30,000 個以上電台，建構於開放的 Radio Browser 目錄。可安裝、免帳號。
* [SolveMyMedia](https://solvemymedia.com)：100% 重視隱私、用戶端運行的影片與音訊處理套件（壓縮、轉檔、剪輯、轉錄），採用 WebAssembly 技術。
* [Open Guitar Chords](https://openguitarchords.com/tools)：瀏覽器端吉他練習套件，包含調音器、節拍器、和弦辨識器、音階查詢與指板訓練器。
* [90s Situation Scapes](https://www.vagushq.com/apps/90s-situation-scapes)：私密瀏覽器 PWA，透過原生 Web Audio 播放心理聲學音景以緩解感官過載。
* [Frettle](https://frettle.gruvw.com)：適用於吉他、貝斯、烏克麗麗、曼陀林、班鳩琴與鋼琴的和弦與音階視覺化工具。支援移調夾相對音符、特殊調音、內建調音器與節拍器。
* [Rebellions Club](https://www.rebellionsclub.com/)：可安裝的成人（18+）金屬與搖滾酒吧應用程式，收錄超過 2,100 個樂團的官方 YouTube 音樂錄影帶、樂團與曲風頁面、新作發行，以及選配的付費 AI 樂團助理聊天。
* [WaveTinker](https://wavetinker.com/)：瀏覽器音訊工作室，內建 39 種工具（降速＋殘響、重低音增強、8D 環繞、剪輯、轉檔、BPM 與調性偵測）；可匯出 MP3 或 WAV，檔案不會上傳。可安裝。
* [SociHUB](https://socihub.app/en/tools/editing-tools)：透過 WebCodecs 在瀏覽器中執行的影片剪輯、壓縮、裁切與 GIF/MP3 轉檔工具。檔案留存於本機、免註冊、可安裝。
* [Clipalio](https://clipalio.com/en/editor/)：在瀏覽器中執行的免費影片編輯器與單一功能影片工具。可安裝、無需上傳、免註冊、無浮水印。
* [Plenka TV](https://plenka.tv/en/)：可安裝的跨平台媒體中心 PWA，提供電影與影集目錄、官方預告、免費公有領域 Open Movies、附帶 EPG 電子節目表的即時電視頻道，以及智慧型電視同步功能。
* [PulsarKit](https://pulsarkit.com/audio/flac-to-mp3)：在瀏覽器中將 FLAC 轉檔為最高 320 kbps 的 MP3，並保留標籤與專輯封面；屬於超過 200 種本機端免費檔案工具之一，免註冊。
* [Pultonaut](https://pultonaut.app/live/)：電視風格播放器，收錄 iptv-org 目錄中約 5,000 個免費即時電視頻道與 25,000 個廣播電台，支援頻道號碼、節目表與鍵盤遙控。可安裝、免帳號，支援 12 種語言。
* [Chroma Pocket](https://haidood.github.io/chroma-release/pocket/)：免費支援離線的 8 軌 WebAudio 合成器、鼓機與 Groovebox，無需登入。
* [TranscribeFile](https://transcribefile.com/)：使用 OpenAI Whisper 在瀏覽器本機端執行的免費音訊與影片轉錄工具；可匯出 TXT、Word、SRT 與 VTT，可安裝並在首次下載模型後離線使用。
* [isLiberty](https://isliberty.org)：與朋友同步觀看 YouTube、Twitch、VK Video 與 Rutube 的房間，內建文字與語音聊天。免註冊。
* [TranscribeLocal](https://transcribe.abdell.dev/)：使用 Whisper 在瀏覽器中轉錄音訊與影片並匯出字幕。檔案留存於本機，下載模型後即可離線運作。免費、免帳號。
* [frameyeet](https://frameyeet.com/app/)：免費影片編輯器，可將長篇遊戲錄影與旅遊 Vlog 轉為直式短片。影片於裝置本機處理，不上傳、免註冊、無浮水印，首次造訪後即可離線運作。
* [Vizz.fm](https://vizz.fm/app/)：音樂視覺化工具，可即時回應系統音訊、本機檔案、SoundCloud 連結、網路廣播或麥克風輸入。可安裝、免帳號。
* [Marly Studio](https://marly.studio/)：將長影片與實況錄影轉換為附字幕的直式短片。於瀏覽器中執行並由伺服器端處理。免帳號每週可免費處理 1 小時影片（含浮水印）。

### 商業與理財

* [Peanut Split](https://peanutsplit.com)：透過連結即可分攤團體費用，免帳號。支援離線、可安裝至主畫面。開源專案（AGPL）。
* [FarmOS](https://farmos.app/)：農場紀錄管理工具。
* [FinCalc](https://fincalc.cc)：離線優先的財務計算機套件，支援貸款、複利、NPV/IRR 與債券計算；無廣告、無追蹤、免註冊。
* [Freelancer](https://m.freelancer.com/messages)：在線上雇用適合各類工作的自由工作者。
* [Invoice Otter](https://invoiceotter.com)：使用 AI 傳送報價單與發票、即時收款並追蹤支出。
* [JustInvoice](https://justinvoice.netlify.app/app)：完全在瀏覽器中離線運作的直覺式發票管理工具。
* [Kinjar](https://app.kinjar.app/)：適合情侶與家庭的共同家用預算工具：依收入比例分配信封預算、雙方共用帳本，並由 AI 辨識收據與銀行對帳單。
* [MoneyTracker](https://moneytracker.cc/)：個人財務追蹤網頁應用程式。
* [MTGStocks](https://www.mtgstocks.com/news)：《魔法風雲會》（Magic the Gathering）卡片價格追蹤工具。
* [obrotomierz](https://app.obrotomierz.pl/)：追蹤波蘭銀行優惠、定存與儲蓄帳戶的條件與期限（波蘭文）；可安裝。
* [pix2qr](https://pix2qr.xyz/)：在瀏覽器本機端產生、讀取與重新渲染巴西 PIX 付款碼；可安裝並支援離線。
* [Rydeen](https://rydeen.app/)：個人任務管理應用程式。
* [Simple Currency Converter](https://currency-converter.now.sh)：簡易匯率換算器。
* [Skcript](https://www.skcript.com/)：Ruby on Rails 顧問服務。
* [SplittyPie](https://splittypie.com)：輕鬆分帳工具。
* [Taskade](https://www.taskade.com)：結合專案管理、AI 代理與自動化的網頁工作區。
* [Tender](https://app.tender.run/create-account)：個人理財應用程式。
* [TuxBank](https://tuxbank.app)：預算行事曆，本機優先，支援選配的端對端加密（E2EE）同步。
* [Vaulted](https://vaultedworth.com)：本機優先的淨資產追蹤 PWA，免帳號、無須連結銀行且不經伺服器。
* [WalletLens](https://walletlens.live) — 淨資產追蹤 PWA — 支援加密貨幣、股票、黃金、法幣與現金。可安裝、支援離線、免帳號。
* [DeclaRenta](https://declarenta.com/)：將 Interactive Brokers、Degiro 等海外券商報表轉換為西班牙報稅表（Modelo 100、720、721）所需數字，於瀏覽器內免帳號計算；可安裝且開源。
* [Fluid](https://fluidwallet.dpdns.org)：開源、非託管加密貨幣錢包，支援 61 條鏈。僅需助記詞、免 KYC。
* [BioWallet](https://biowallet.metaspace.bio/app/)：開源（AGPL-3.0）、非託管以太坊錢包；金庫金鑰由本機臉部掃描推導產生。可安裝、免帳號、無分析追蹤。
* [Abacvia](https://abacvia.com)：31 種免費個人理財計算機（公式透明可見）、可編輯的 Excel/Sheets 範本，以及本機優先的記帳工具；可安裝、離線運作、免註冊。
* [TallyCrisp](https://tallycrisp.com)：離線優先的多帳本記帳 PWA，採用 IndexedDB 儲存、銀行 CSV 匯入、含動態公式的 Excel 匯出，以及選配的 OAuth 2.1 MCP 語音記帳；可安裝，15 天試用免註冊。
* [CofreAdmin Wallet](https://cofreadmin.gfin.app/)：建構於 Base 鏈的遊戲化、自託管 USDC 錢包，具備獨立金庫與免 ETH Gas 費功能。
* [AuraInvoice](https://aurainvoice.com)：雲端發票開立、庫存自動扣減、AI 收據 OCR、工時追蹤與即時損益報表。
* [OnceBill](https://oncebill.xiaomidi.fun/)：離線優先的承包商發票與報價單 PWA，採用精確的整數分計算、50% 訂金追蹤與清晰的瀏覽器 PDF 列印；免帳號。
* [Intaj Invoice](https://intaj.shop/tools/invoice-generator/)：免費瀏覽器端發票與報價單製作工具，免帳號。可安裝，首次造訪後可離線運作並匯出 PDF；資料留存於本機。
* [MASHINA](https://github.com/kosavan/mashina)：自架汽車記錄簿，用於記錄油資與保養費用。支援離線新增，重新連線後自動同步。
* [Barabar](https://peteti-avinash.github.io/barabar/)：免帳號、免伺服器的離線團體分帳工具。可透過連結、QR Code 或檔案分享群組。開源（MIT）。
* [StarGate](https://stargate.zone/app)：可安裝的應用程式，用於將 Telegram Stars 兌換為加密貨幣或進行跨鏈兌換。付款前顯示精確金額，兌換期間採託管機制。
* [Mileage Log Rebuilder](https://tanglement.ai/mileage-log-rebuilder/)：從 Google 地圖時間軸匯出、行事曆或行程清單重建過去的里程紀錄，無需上傳任何資料。免費版支援 15 趟行程，一次付費 US$19 解鎖無上限。

### 通訊與社群

* [Aster Mail](https://app.astermail.org/)：端對端加密電子郵件，支援 PGP、別名與自訂網域。
* [Bloom Pro](https://bloompro.de/)：Bloom Pro – 你的種植日誌，追蹤植物生長歷程。
* [Chitchatter](https://chitchatter.im/)：安全的點對點聊天室，無伺服器、去中心化且閱後即焚。
* [Datememe](https://www.datememe.com)：線上交友平台。
* [emberclear](https://emberclear.io)：加密聊天室，無歷史紀錄、無日誌。
* [ghChat](https://github.com/aermin/ghChat)：GitHub 聊天應用程式。
* [Google Duo](https://duo.google.com/)：視訊通話。
* [LivePoll](https://freelivepoll.com/)：免費即時投票工具。參與者掃描 QR Code 即可用手機投票，結果會即時更新於螢幕上。
* [Medium](https://medium.com/)：寫作平台。
* [Messages for web (by google)](https://messages.google.com/web/)：Google 訊息網頁版。
* [Neuro-Kindred](https://neuro-kindred.com)：專為神經多樣性成年人設計的免費交友網頁應用程式——步調平靜、無須滑卡，內建 AI 自介助手、以興趣「小石子」取代按讚、小遊戲與共同觀影房間。
* [Similar Worlds](https://similarworlds.com/)：Experience Project 替代平台，尋找興趣相投的人。
* [Social Booster Up](https://socialboosterup.com)：點對點創作者探索平台、社群互動交換與免費創作者成長工具。
* [Telegram](https://web.telegram.org/)：Telegram 網頁版應用程式。
* [Threema Web](https://web.threema.ch/)：將安全與隱私放在首位的即時通訊軟體。
* [Tinder](https://tinder.com)：交友應用程式。
* [Twitter](https://twitter.com)：微網誌平台。
* [iRIS Voice](https://iris.neonnull.xyz)：語音優先的 AI 助理，可過濾來電、朗讀新聞並執行任務。
* [flashbit](https://flashbit.mingstrader.workers.dev/)：雙語論壇，用於尋找相似的想法，並內建私密離線筆記本。
* [Portal Messenger](https://messenger.portal.ai)：以你的語氣透過自己的帳號回覆 Telegram、WhatsApp、Messenger 與 Instagram 訊息；涉及金錢、時間與承諾時會暫停等待你的確認。
* [Lokha Connect](https://lokhaconnect.com/)：免費通訊軟體，支援群組聊天、限時動態、短影音與 GIF。以電子郵件註冊，無需手機號碼。
* [Lokha Hub](https://lokhahub.com/)：以主題中心、目標與任務、新聞及社群評論為核心的免費社群網路。
* [MoveChat](https://movechat.app/)：認識走相同路線的旅人並與他們聊天。
* [Moot](https://moot.fyi/)：瀏覽社群討論、追蹤使用者，並離線閱讀近期儲存的動態。

### 開發與設計

* [3D House Editor](https://3dhouseplanner.com/app2.php)：免費 3D 平面圖規劃工具。
* [ampproject](https://www.ampproject.org)：網頁元件框架。
* [ArtboardLab](https://artboardlab.com)：免費瀏覽器端設計師工具——圖片壓縮與 Adobe Illustrator `.ai` 檢視/轉檔器（SVG、PNG、PDF）；檔案絕不上傳。
* [Bento-starter](https://bento-starter.firebaseapp.com)：用於快速開發 PWA 的開源全端解決方案。
* [bundle](https://bundle.js.org/)：快速簡便地線上打包、最小化與壓縮（gzip 與 brotli）ts、js、jsx 與 npm 專案，並顯示最終檔案大小。
* [Christmas Card Creation](https://buckthem.com/christmascards/)：在瀏覽器中用照片製作聖誕卡——提供 150 種邊框、濾鏡、拼貼與賀詞，免費下載標準畫質。
* [ColorBeta](https://colorbeta.com)：進階 CSS 漸層產生器。
* [Demo PWA](https://github.com/gokulkrishh/demo-progressive-web-app)：示範離線支援、推播通知、背景同步等功能的範例 PWA。
* [DevDocs](https://devdocs.io/)：API 文件瀏覽器。
* [DevOmniTools](https://www.devomnitools.com)：隱私優先、支援離線的開發者工具套件，提供用戶端 cURL 轉換器、JWT 解碼器、AES-256 加密與程式碼格式化工具。
* [Hyperdraft](https://hyperdraft.rosano.ca)：將文字筆記轉換為網站。
* [JSON Formatter](https://jsonformatter.live/)：極簡 JSON 格式化工具。
* [Launchlet](https://launchlet.dev)：使用 JavaScript 或 CSS 自訂任何網站。
* [Lightframes](https://www.lightframes.si/editor)：開源照片編輯器，支援 RAW、XMP 預設檔與 `.cube` LUT。可離線運作、無需上傳。
* [Make Better Software](https://makebetter.software)：提升軟體品質標準。
* [MYHELLOIOT](https://adrianromero.github.io/myhelloiot/)：MQTT 用戶端應用程式。
* [PhotoFresco](https://photofresco.com/)：免費可安裝的瀏覽器影像編輯器，支援圖層、遮色片與 PSD 匯入/匯出；載入後可離線運作。
* [Photopea](https://www.photopea.com/)：線上照片編輯器。
* [Photoyam](https://photoyam.com/)：支援圖層的照片編輯器（可開啟與儲存 PSD），另附圖片、PDF、GIF 與影片工具。檔案於裝置本機處理；安裝後可離線運作，免註冊。
* [PixelCraft](https://pixelcraft.web.app)：像素藝術編輯器。
* [Rawnd](https://rawnd.app/app)：在瀏覽器中離線篩選與沖圖相機 RAW 照片。
* [Regex101](https://regex101.com/)：建立、測試與除錯正規表示式。
* [Shademix](https://shademix.com)：免費色彩工具組——滴管工具、10 種色票系統比對（RAL、NCS、Pantone 對應色）、OKLCH 配色、WCAG 對比度檢查、CMYK 警示與 11 種匯出格式。完全於用戶端執行，免註冊。
* [SignOps Web Push Tester](https://signops.dev/tools/web-push-test/)：免帳號向自己的瀏覽器發送測試 Web 推播，以檢查 Service Worker 與作業系統通知設定。
* [SVGOMG](https://jakearchibald.github.io/svgomg/)：SVGO 圖形化介面。
* [Termdeck](https://termdeck.io)：針對運行於個人裝置上的 Claude Code、Codex 與 Grok 程式代理 CLI 的瀏覽器控制面板。可安裝，當代理需要核准工具呼叫時發送 Web 推播通知。
* [Themer](https://themer.dev)：適用於編輯器、終端機、桌布等的佈景主題產生器。
* [TurboPixel](https://turborium.github.io/turbopixel/)：像素風相機 PWA。
* [Vibe Slip](https://vibeslip.app)：將 Spotify、Apple Music 或 Last.fm 的聽歌紀錄轉換為感熱紙收據、票券與限時動態風格卡片。
* [webpushtest](https://webpushtest.com/)：Web 推播通知示範工具。
* [Online Notepad With Share](https://onlinenotepad101.org/)：線上記事本 – 免費線上文字編輯器與筆記分享工具。
* [Share Text Online Live](https://share-text.org/)：線上即時文字分享——使用安全連結與 QR Code 建立、編輯並分享文字 – 免登入與註冊。
* [Xprite](https://xprite.cc/)：免費開源的像素藝術與動畫編輯器。可安裝、初次快取後支援離線，相容 `.ase`/`.aseprite` 檔案並支援觸控與手寫筆輸入。
* [Data Swiss Army](https://quietstack-labs.github.io/data-swiss-army/)：在瀏覽器中轉換 CSV、JSON、SQL INSERT 語句與 Markdown 表格。可安裝並支援離線；資料絕不離開裝置。開源（MIT）。
* [VSCode Web](https://vscode.dev)：你所熟悉的 VS Code，直接在瀏覽器中執行。
* [500Toolbox](https://www.500toolbox.com/)：超過 500 種完全在瀏覽器中執行的免費工具：PDF、圖片、轉檔、計算機與開發者公用程式。
* [Blinkql](https://blinkql.karthik.nz)：在離線狀態下使用 SQL 查詢 CSV、Excel、Parquet 與 SQLite 檔案；檔案留存於本機。
* [Planispan](https://planispan.github.io/planispan/)：離線測量 PDF 平面圖並匯出數量計算清單。圖面留存於本機。
* [DrawMini](https://drawmini.com/app/)：採用 Windows 11 小畫家版面的免費繪圖編輯器，適合非 Windows 使用者，免帳號且無 AI 功能，首次造訪後支援離線。
* [ABR Image Tools](https://imagetools.abdell.dev/)：專為截圖與使用手冊設計的圖片編輯器。自動偵測個資與臉部以供遮蔽，並可加入箭頭、編號步驟與文字。於瀏覽器執行，免費且免帳號。
* [Prism](https://thamaraiselvans2005.github.io/prism/)：在裝置本機端比較不同文字尺寸下的結帳介面翻譯標籤，並檢查 JSON 翻譯檔。
* [notifySphere Web Push Test](https://notifysphere.net/try)：免帳號向自己的瀏覽器發送真實的 Web 推播通知，以檢查權限、Service Worker 與系統通知設定。

### 教育與閱讀

* [AIQ](https://aiq.ph)：免費 PWA，教導 5–18 歲兒童與青少年 AI 素養，依據四種年齡模式（Explorer、Builder、Hacker、Architect）調整介面、遊戲化元素與內容深度。無廣告、免帳號；課程開源（CC BY 4.0）。
* [Booksie](https://www.booksie.org/)：免費兒童繪本故事書開放目錄，可立即閱讀。
* [EPUB Player](https://epubplayer.com)：功能完整的有聲書播放器，具備類似 Audible/Spotify 的體驗，採用本機 TTS 模型。完全在瀏覽器內將 EPUB 轉為有聲書。
* [Shiori](https://shiori-v1.vercel.app)：開源 AI 學習夥伴——SRS 間隔重複字卡、GPA 預測器、Gemini AI 讀書計畫、AI 測驗產生器與習慣追蹤器。可安裝 PWA、支援離線與 Google Classroom 同步。[GitHub](https://github.com/kaorii-ako/Shiori-v1)
* [Kommit](https://kommit.rosano.ca)：建立字卡並透過間隔重複法學習。
* [Ordkort](https://ordkort.com)：支援 60 種語言的間隔重複（FSRS）字卡：依主題分類的單字表、字典、文法書與逐字解釋的翻譯器。免帳號、可安裝、支援離線。[GitHub](https://github.com/silicq/ordkort)
* [PracticeLoop](https://teal-semifreddo-cad4ad.netlify.app/)：放慢速度並循環播放 YouTube 影片，搭配漸進式速度訓練來練習音樂。
* [Room TBA](https://room-tba.uplb.tools)：支援離線的校園地圖 PWA，基於 OpenStreetMap 資料尋找教室、課表與交通路線。
* [StudyArena](https://studyarena.com)：免費盲測比較三個 AI 回答，投票後再揭曉背後的模型。
* [Swahili Dictionary](https://swahili-dictionary.com/)：離線史瓦希利文－英文雙向字典。
* [Timetable](https://leoherrmann.github.io/timetable/)：互動式可編輯課表／時刻表。
* [Tutor Portfolio PWA](https://englishextra.gitlab.io/)：家教作品集 PWA。
* [Unalengua IPA Translator](https://unalengua.com/ipa)：轉換為國際音標（IPA）。
* [WordDB](https://www.worddb.com)：找字工具、同義詞典、字典、填字遊戲解題、押韻查詢等。
* [Room TBA](https://room-tba.uplb.tools)：UPLB 校園教室查詢工具，具備離線 PGlite 快取且為可安裝 PWA。
* [Poetica tibi](https://poeticatibi.netlify.app/)：葡萄牙語詩歌 PWA，支援隨機探索詩作、關鍵字搜尋、分享、安裝體驗及螢幕閱讀器友善導覽。
* [Whiteboard](https://whiteboard.marcopontili.com)：使用 Excalidraw 繪製草圖、加入 LaTeX 數學公式與 Markdown 筆記並匯出 PDF。支援離線；白板資料留存於瀏覽器中。
* [AshuTeacher](https://ashuteacher.vercel.app)：AI 語音黑板、涵蓋 195 國的課綱學院、PDF/照片考卷解題、具備即時 AI 口試模擬的 6 階段專題與論文工作室，以及支援 100 多種語言的 3D 字卡。可安裝 PWA 並支援 Android TWA。[GitHub](https://github.com/sanzaya-p/ashuteacher)
* [Stackapella](https://app.stackapella.com/)：一次學習一個聲部的和聲，接著逐軌錄製疊加成完整的阿卡貝拉編曲。可安裝且開源。[GitHub](https://github.com/Stackapella/stackapella)
* [Spatial Continuum Oncology](https://lucacelebrano.me/spatial-continuum-oncology/)：互動式生物物理空間腫瘤學模擬器與用於組織傳輸建模的 3D 反應擴散 PDE 視覺化工具。[GitHub](https://github.com/Lukecele/spatial-continuum-oncology)
* [MedTerminal](https://cardio-thoracic-medterminal.vercel.app)：互動式 3D 心胸醫學教育平台，提供動態心電圖模擬、真實 Littmann 心音圖與主動回憶測驗模組。[GitHub](https://github.com/Lukecele/cardio-thoracic-medterminal)
* [EchoTalk](https://alisolphp.github.io/EchoTalk/)：離線口說跟讀（Shadowing）練習工具：聆聽、跟讀、錄音並比較。可安裝、支援離線、免登入。
* [TwirlPick](https://twirlpick.com/)：適合課堂與團體的可安裝隨機抽選工具：轉盤、跳過缺席學生的點名器、避免重複分組的產生器、附專屬私密連結的交換禮物抽籤，以及公開可驗證的抽獎工具。支援離線、免註冊、10 種語言。
* [Ram Accessible Reader](https://ram-accessible-reader-ramsram902-4060.vercel.app/)：專為視障讀者設計的免費無障礙電子書庫：超過 2,329 本書籍、考古題與 AI 學習助理。
* [PencilPage](https://pencilpage.com/)：可列印的練習單產生器，支援習字、附解答數學題、找字遊戲、迷宮與賓果，可直接列印或存為 PDF。可安裝、免帳號。
* [Codebusters Speed Guide](https://liybrary.github.io/codebusters-speedpractise/): 科學奧林匹亞密碼破解（Codebusters）練習工具，內建 3,000 道以上歷屆競賽密碼、計時器與摩斯／培根密碼字卡。免費、無廣告、免帳號、支援離線。
* [Geography Bee Practice](https://liybrary.github.io/geography_bee/)：首都、國旗、美國各州、河流與地標測驗，附計時競賽回合。免費、無廣告、免帳號、支援離線。
* [Sound Garden](https://liybrary.github.io/sound_garden/)：適合初學者的自然發音遊戲（混音、二合字母、母音組合），支援語音朗讀。免費、無廣告、免帳號、支援離線。
* [Parle French Sound Lookup](https://levindong2026.github.io/parle-french-pronunciation-data/sound-lookup/)：依拼法或 IPA 查詢法語發音並比較例字，首次載入後支援離線。
* [Kerno](https://readkerno.com/)：本機優先的離線 EPUB、PDF、FB2、MOBI 與 CBZ 閱讀器 PWA，提供純黑 OLED 深色模式、4 色螢光筆、16 國語言單字翻譯＋FSRS 複習、Obsidian Markdown 與 Anki CSV 匯出，以及免費公有領域經典書庫。免帳號。
* [Unshut](https://unshut.org/app) - 在沒有網路的情況下用語音提問。內建急救、安全飲水、求生手冊、街道地圖與完整英文維基百科，儲存於手機本機並於一秒內進行語意搜尋。免費、免帳號、無廣告。[GitHub](https://github.com/KyleClouthier/unshut)
* [ArabSkyPedia](https://arabskypedia.com)：免費阿拉伯天文參考工具，提供互動式星圖、各阿拉伯城市今夜星空、阿拉伯星名與二十八宿資料。免帳號、可安裝、支援離線。
* [Narrata](https://kernel-hunter.github.io/narrata/)：開源 PDF、EPUB 與網頁朗讀應用程式，朗讀時逐字反白。語音合成於瀏覽器執行，一次性下載後可離線運作。
* [PuzzleBindery](https://puzzlebindery.com/app)：製作完整的益智遊戲書：找字、數獨、填字、迷宮與另外五種題型，附解答、封面與可列印 PDF。可安裝、支援離線、檔案留存於本機。免費匯出含浮水印。
* [PageLock Reader](https://pagelock-reader.app)：先閱讀再用手機——讀完指定進度後才會解鎖其他應用程式。鎖定功能為選配。家長可設定 PIN 碼並為每位小孩自訂目標。免登入即可閱讀超過 200 本經典書籍。
* [PaperAloud](https://paperaloud.xiaomidi.fun/)：離線優先的學術 PDF 有聲閱讀器，採用本機 Kokoro-82M WebGPU/WASM 神經網路語音合成，支援雙欄重排與智慧跳過引註；無需上傳或註冊。
* [Word Atlas](https://0xlei.tech/words/)：開源視覺化英語與雅思（IELTS）單字 PWA，內建 7,298 張情境插圖、14,596 句英美發音例句、字族關聯與本機優先 FSRS-6 間隔重複。免註冊、無廣告（MIT + CC BY 4.0）。[GitHub](https://github.com/designfuchen/word-atlas)
* [ABReader](https://reader.abdell.dev/)：支援 EPUB、PDF 與其他電子書格式的閱讀器，提供畫線、筆記、單字複習與文字轉語音功能。書籍留存於本機，免費且免帳號。
* [TraceMe](https://nujgnoix.github.io/TraceMe/)：專為 3–7 歲兒童設計的離線字母與數字描寫練習本 PWA——涵蓋 26 個大寫、26 個小寫字母與 0–9 數字，附筆順示範、英語發音與本機進度紀錄。開源（MIT）。[GitHub](https://github.com/nujgnoix/TraceMe)
* [Zigrove](https://zigrove.com/)：搭配離線音訊與間隔複習練習漢字與拼音。可免帳號試用一堂課，後續需免費註冊。
* [KanaPanel](https://kanapanel.com/app)：專為低視能者設計的日本漫畫閱讀器。AI 會讀取你自己的 PDF 或圖片，並將對話以大字顯示於每個畫格下方。需 Google 登入（18+）。閱讀與一次 AI 轉換免費，後續需使用自己的 Gemini 金鑰或購買方案。[GitHub](https://github.com/elgansayer/KanaPanel)
* [Worksheet Maker](https://omerfatihozdemir3866-cyber.github.io/adaptive-worksheets/)：適用於小學 1–4 年級的自適應可列印練習單，會根據孩子的錯誤調整題目。可透過相機在本機端批改鉛筆作答的紙本。免帳號、可安裝、支援離線。[GitHub](https://github.com/omerfatihozdemir3866-cyber/adaptive-worksheets)
* [Hanstella](https://words.iluming.tech)：免費離線優先的華語詞彙 PWA，涵蓋 HSK 3.0（1–9 級）全部 11,000 個詞彙，附多維度 FSRS 字卡、22,000 句分級例句、語音、互動筆順練習與 9 種語言介面。無廣告、免帳號。
* [Quiet Class](https://sivochka.com/bouncy/en/)：適合投影到電視或投影機的教室音量計，教室越吵球跳得越高，並附帶任務計時器。麥克風音訊於裝置本機處理；可安裝，首次造訪後支援離線。

### 遊戲與娛樂

* [2048 Game](https://play2048.co/) 2048 遊戲。
* [Air Horner](https://airhorner.com/)：氣笛音效玩具。
* [AuraCity](https://auracity.lol)：基於 Overture Maps 超過 307,000 個真實地點的排行榜遊戲——為你最愛的酒吧、咖啡廳或公園累積「Aura」，將其推上城市、國家與世界排名。
* [Backgammon](https://nenadalm.github.io/backgammon/)：西洋雙陸棋遊戲，支援本機雙人對戰（無單人模式）。
* [Candarra](https://candarra.com/game/)：成人（18+）離線真心話大冒險派對遊戲，支援 2–10 人共用一支手機遊玩。免帳號。
* [Colosseum](https://naramsim.github.io/Colosseum/)：以精美介面展示寶可夢。
* [Crazy Dice](https://crazydice.netlify.app)：簡易擲骰子應用程式。
* [Cybercar](https://cybercar.pages.dev)：免費霓虹街機生存遊戲，包含道具強化、可解鎖主題、頭目戰與全球排行榜。
* [Ellaz](https://ellaz.fun/)：適合兒童與成人的免費瀏覽器遊戲，支援英文、希伯來文、西班牙文、法文與瑞典文，支援離線、免帳號、無廣告。
* [Falling Nikochan](https://nikochan.utcode.net)：簡單可愛的節奏遊戲，任何人都能創作與分享譜面。
* [Farmhand](https://www.farmhand.life/)：掌上農場資源管理遊戲。
* [Friends-Hunt](https://friends-hunt.zockability.de/app/)：仿熱門 YouTube 企劃風格的實境地理遊戲。
* [Kenku](https://kenku.fun/)：離線優先的《龍與地下城》5e 角色卡應用程式（俄文介面）。
* [Life counter](https://nenadalm.github.io/life-counter/)：雙人生命值計數器應用程式，支援遊戲設定檔與增減計數。
* [Lunidex](https://lunidex.app)：開源寶可夢工作區，含可安裝 PWA、圖鑑、TCG 收藏追蹤、組隊、對戰工具、測驗與進度追蹤。
* [Math Riddles](https://mathriddles.netlify.app)：有趣的數學謎題。
* [Memory Game PWA](https://pwa-memory-game.surge.sh/)：訓練記憶力的小遊戲。
* [MoodMovie](https://moodmovie-app.github.io/)：依心情推薦電影與影集——選擇當下感受，取得個人化片單與合法串流連結。
* [MovePlay](https://moveplay.gg)：網路攝影機體感遊戲——你的身體就是控制器。超過 40 款免費遊戲（深蹲、切水果、閃避）可於瀏覽器即時遊玩；相機影像於本機處理。
* [Murlok.io](https://murlok.io/)：《魔獸世界：暗影之境》數據工具。
* [My Nine Games](https://myninegames.com/)：免費製作「影響我最深的 9 款遊戲」3×3 九宮格圖片，可匯出正方形、4:5 或限時動態尺寸，免登入。
* [Othello](https://othello-rust.web.app/)：與電腦對戰的黑白棋遊戲。
* [Pip](https://playpip.io)：對抗 AI 對手的單人德州撲克。使用虛擬籌碼、免帳號、無廣告，可安裝並離線遊玩。開源（MIT）。
* [Play Park](https://harborplay.us)：免費家庭遊戲——益智問答、單字謎題、記憶配對等。免帳號、無廣告。
* [Player order selector](https://nenadalm.github.io/player-order-selector/)：隨機決定玩家順序的工具。
* [Pokedex](https://pokedex.org/)：寶可夢圖鑑索引。
* [PokeQuest Wiki](https://pokequest.wiki/)：寶可夢資料搜尋工具。
* [PomoMons](https://pomomons.io)：番茄鐘計時器，每完成一次專注時段即可孵化並收集一隻生物。可安裝、支援離線、免帳號。
* [PWA-NES](https://pwa-nes.vercel.app/)：8 位元紅白機（NES）模擬器。
* [Reely](https://www.reely.space)：基於 TMDB API 的電影與影集探索工具——即時套用篩選器、⌘K 搜尋、待看清單與觀看紀錄。可安裝、支援離線、開源。
* [Slitherlinks](https://slitherlinks.com)：免費線上數迴（Slitherlink）謎題平台，收錄超過 1,900 道題目、每日挑戰與全球排行榜。
* [Solitaire](https://internetsolitaire.com/)：輕量級 PWA 接龍紙牌遊戲，支援線上與離線遊玩。
* [Soodoku](https://soodoku.com/)：進階數獨遊戲，支援線上與離線，無廣告與干擾。
* [Stillgrid](https://stillgrid.app)：變體數獨遊戲（X 型、不規則、殺手數獨），涵蓋 6×6–16×16 尺寸、依技巧分級難度，支援離線。
* [Trick or Take](https://trickortake.com/)：內建即時語音聊天的多人萬聖節搶糖果 PWA 遊戲。
* [Virus Wars](https://nenadalm.github.io/virus-wars/)：病毒戰爭遊戲，支援本機多人對戰（無單人模式）。
* [Yahtzee](https://zpix1.github.io/yahtzee/)：快艇骰子產生器。
* [PickerSpin](https://pickerspin.co)：可安裝的幸運轉盤、擲骰子與賓果叫號工具——支援離線、免註冊，採用 Web Crypto API 確保可驗證公平性。
* [GameScore](https://gamescore.cards)：離線優先的桌遊計分器，內建 50 多款遊戲專屬範本與可分享的勝利卡片。
* [Arkai](https://arkai.win/)：九款免費瀏覽器遊戲，其中兩款為原創每日謎題。整個遊戲庫（不到 1 MB）首次造訪即儲存並可離線遊玩。無廣告、免註冊。
* [StudyLife](https://studylife-demo.lktec.org)：自架學習管理工具——行事曆、考試／讀書計畫、專注計時器、筆記與進度儀表板，為可安裝 PWA 並擁有多款擴充套件（瀏覽器外掛、CLI、VS Code、Telegram、Discord、Home Assistant...）。[GitHub](https://github.com/lukislp/studylife)
* [Lagario 3](https://lagario.thomasar.dev)：免費多人遊戲，透過真實重力操控星球成長：繞行恆星、重力彈弓加速並撞擊對手。提供 5 種模式、電腦對手與連結分享點對點房間，免帳號。
* [Fame Boy Color](https://thorium.github.io/fame-boy-color/)：以 F# 撰寫的 Game Boy 與 Game Boy Color 模擬器；可安裝、支援離線與連線對戰。
* [FsLemming](https://thorium.github.io/FsLemming/)：以 F#（Fable）撰寫的《旅鼠總動員》風格益智遊戲；可安裝並支援離線。
* [Kasino](https://thorium.github.io/Kasino/)：傳統芬蘭紙牌遊戲 Kasino 與 Laistokasino，支援 2–4 位玩家（真人或電腦）。
* [IQMAXXING](https://iqmaxxing.org/)：免費、免帳號的工作記憶與專注力訓練：雙重、四重、單重與 3D n-back、數字與 Corsi 廣度、反應時間、go/no-go 與 Stroop 測驗。可安裝並支援離線，完整紀錄並繪製圖表。
* [Play Color Guesser](https://playcolorguesser.com/)：在 20 秒內憑記憶選出標誌、國旗、寶可夢或足球隊徽的精確顏色，提供每日挑戰與連結對決。
* [OUTATIME 88](https://mutaafaziz.com/outatime/)：霓虹時空穿越街機賽車遊戲，時速達到 88 mph 即穿越至另一個時代，支援連結邀請好友連線對戰，造訪一次後即可離線遊玩。
* [Together](https://together.game/)：適合深度對話的問答遊戲：每個人私下回答同一個問題，隨後同時揭曉所有答案。免費且免帳號遊玩。
* [Oops! I'm Just Here to Fix the Wi-Fi](https://oopswifi.github.io/)：以 AI 生成照片與中文 AI 配音呈現的戀愛實境秀喜劇視覺小說；支援英文、簡體與繁體中文。序章與第一章免費免帳號，完整版一次性購買 US$1。可安裝。
* [Matchaty](https://matchaty.pages.dev/)：免費阿拉伯語足球 PWA，提供賽程、即時比分、積分榜、新聞與比分預測。免註冊。
* [Lemur Blocks](https://lemurblocks.heylogram.com/)：免費像素風攀爬遊戲：狐猴從森林一路爬向山頂，橫跨 33 個區域，包含挖掘方塊、製作裝備與星球間飛行。
* [Word Ladder Game](https://getwordladder.com/)：手感紮實的每日單字階梯（Word Ladder）與 79,648 字 ENABLE2K 單字接龍離線 PWA，內建最短路徑 BFS 求解器、無廣告與可列印課堂學習單。
* [Tenpai.gg](https://tenpai.gg/)：在瀏覽器遊玩或安裝為網頁應用程式的日本立直麻將。提供從真實對局擷取並由引擎解析的每日免費何切謎題，免帳號。
* [Seven Half Club](https://sevenhalf.club/)：免費經典西班牙牌組「七點半」（7½）成人（18+）紙牌遊戲，僅使用虛擬籌碼。可離線對戰 AI 或線上與朋友同樂。可安裝。
* [Minimal Sudoku](https://www.minimal-sudoku.com/)：免費無廣告的經典 9×9 數獨 PWA，支援離線遊玩、8 個純邏輯難度等級、每日共用謎題與逐步解題策略指南。免帳號。
* [XSolitaire](https://xsolitaire.io/)：支援 17 種語言的接龍、電腦對戰紙牌遊戲與益智謎題。免費、可安裝、支援離線、免帳號。
* [Poison Game](https://games.poisongames.workers.dev/en/)：43 款免費瀏覽器遊戲，涵蓋益智、紙牌、街機到線上合作 3D 射擊遊戲，支援 6 種語言。可安裝，開啟過一次的遊戲皆可離線遊玩。免帳號（含廣告）。
* [Stratum Protocol](https://sgame.to/)：多人商業模擬遊戲，包含玩家經營公司、商品交易與貨運網路。需網路連線與免費帳號。
* [3650.fun](https://3650.fun/)：超過 39 款超輕量（約 35 KB）HTML5 休閒遊戲（益智、街機、桌遊、接龍、雙人遊戲），支援 50 種語言（含 5 種從右到左書寫語言）——可安裝 PWA、支援離線、無廣告、免註冊。
* [Loulabi Éveil](https://loulabi.stratimaagency.workers.dev)：適合 0–3 歲幼兒與家長共玩的溫和詞彙遊戲，支援法文、英文與韓文。可安裝 PWA，於瀏覽器執行。
* [Watch Peak](https://www.watchpeak.app)：以逐季熱度圖比較影集各集評分，並可儲存圖表離線檢視。免費且開源。
* [PlayDailyNow](https://playdailynow.com/)：免費可安裝的每日瀏覽器益智、問答與認知基準測試遊戲。
* [Matum Games](https://matumlabs.com/play/)：提供克朗代克、蜘蛛紙牌、新接龍、麻將連連看與紅心大戰，支援 10 種語言。離線遊玩、免帳號、無廣告。
* [Paper Generals](https://papergenerals.com/)：免費開源的手繪風西洋棋、中國象棋與日本將棋 PWA，支援離線 AI 對戰、每日謎題與互動教學。
* [Fruities](https://fruities.app/)：西瓜遊戲風格的水果合成遊戲，包含 20 個關卡與雙人對決模式。首次造訪後支援離線，免帳號無廣告，支援英文、葡萄牙文與西班牙文。

### 健康與生活

* [Aerko_](https://aerko.app)：離線優先的粗獷主義（Brutalist）健身與營養 PWA，搭載本機 AI 生物力學分析（MediaPipe）與 AES-256 加密。
* [Alergia España](https://alergia.ai)：提供西班牙 57 個城市當日依物種分類的花粉濃度、空氣品質與紫外線指數，資料取自官方空氣生物學網路。免費、免帳號、無廣告、開放資料（CSV + API，CC BY 4.0）。
* [Archery Note](https://eita115115.github.io/archery-note/)：隱私優先的射箭練習筆記本 PWA——計分、準星刻度、器材紀錄與本機 AI 動作追蹤。免帳號、無廣告、支援離線。
* [Breathing Index](https://breathingindex.com)：氣喘日誌，將空氣品質指標（AQI）拆解為各項污染物，並標記根據個人紀錄影響你的項目。免帳號、開源、離線。
* [Calorie Tracker](https://atlas-asittley.github.io/calorie-tracker/)：免費私密的熱量與三大營養素追蹤器。免帳號、支援離線與條碼掃描；所有資料留存於本機。
* [Care Cards](https://carecards.io)：Care Cards 照護卡片工具。
* [Cat Safe Foods](https://catsafefoods.com)：想和貓咪分享食物嗎？先確認是否安全。
* [Chompass](https://chompass.app/app/)：無廣告的熱量與飲食日記 PWA。本機優先日記與身體數據，支援選配自備金鑰（BYOK）AI 與開放 JSON 匯出。免帳號。
* [ClearLungs](https://clearlungs-app.vercel.app)：免費私密的戒菸連續天數追蹤器。追蹤身體恢復階段、里程碑並分享進度。
* [ContractionTrack](https://contractiontrack.com)：免費私密的產前宮縮計時器。自動標示 5-1-1 規律、支援離線、免帳號、所有資料留存於本機，支援 8 種語言。
* [CuidaLocal](https://marcosmmjr2023.github.io/kit-organizacao-cuidados/cuidalocal-en/)：本機優先的離線英語照護者整理工具，提供無障礙簡易與完整模式、行事曆匯出與本機提醒。
* [Dog Safe Foods](https://dogsafefoods.com)：想和狗狗分享食物嗎？先確認是否安全。
* [DoHabit](https://dohabit.app)：極簡免帳號的習慣追蹤器，擁有原生手機般的體驗。
* [Family Greenhouse](https://familygreenhouse.net)：專為家庭而非單一飼主設計的共同植栽照護工具——共用植物清單、可認領任務與免帳號的限時照護連結。免費支援最多 3 人與 20 株植物。
* [FastTrack](https://fasttrack-app-three.vercel.app)：免費間歇性斷食連續追蹤器，呈現代謝階段與里程碑慶祝。
* [Kinetic Life OS](https://daoyi2026.github.io/kinetic-life-os/)：雙語、本機優先的個人工作台 PWA，整合專案、每日任務、健康、健身、行事曆回顧與靈感——免帳號、無雲端同步，資料留存於瀏覽器並支援 JSON 備份。
* [Forge](https://pwa-workout-tracker-2ymf.vercel.app/) - 輕量級健身紀錄 PWA，採用離線優先架構與跨裝置同步。
* [Longevity World Cup](https://longevityworldcup.com/)：開源長壽運動平台，提供生理年齡計算機、運動員檔案與公開排行榜。
* [nobro.app](https://nobro.app/)：極簡離線優先的訓練課表追蹤器。免帳號、支援可編輯 JSON 課表與 11 種語系。
* [OpenHabitTracker](https://pwa.openhabittracker.net)：寫筆記、規劃任務、追蹤習慣。免費開源、支援離線、免帳號，所有資料留存於裝置本機。
* [Progressive](https://schroedingberg.github.io/progressive/)：本機優先的肌肥大訓練追蹤器，完全離線且採用事件溯源（Event-sourced）架構。
* [Progressive Beer](https://deanhume.github.io/beer/)：Progressive Beer 精釀啤酒範例 PWA。
* [Push or Pay](https://pushorpay.netlify.app)：免費情侶連續紀錄 PWA。守住每日伏地挺身連續天數，否則另一半就能收取趣味「懶人稅」。除邀請連結外免帳號，支援離線。
* [Recipe Jar](https://recipejar.app)：本機優先的食譜收藏工具。貼上連結即可獲得乾淨無廣告的食譜卡，離線無限儲存。免帳號、開源。
* [Rewire](https://rewire-psi.vercel.app)：免費私密的習慣養成連續追蹤器。追蹤恢復階段、解鎖里程碑並分享進度卡。
* [TR8CE](https://tr8ce.app)：胜肽稀釋與劑量計算機，內建即時 U-100 針筒疊加圖、藥瓶追蹤與注射部位輪替圖。可安裝、支援離線，資料留存於裝置本機儲存空間。
* [VapeFree](https://vapefree-app.vercel.app)：免費私密的戒電子煙連續天數追蹤器。追蹤肺部恢復階段、里程碑並分享進度。
* [Veganify](https://veganify.app)：檢查產品是否為純素。
* [Zyklus & Eisprung](https://cstrsk.de/Zyklus/)：免費多語言排卵期計算機與生理期追蹤器。追蹤週期、計算受孕期與排卵日並預測生理期。支援 14 種語言、深色模式、7 種主題與 JSON 備份。免帳號、無雲端。
* [Luna Tarot](https://www.lunatarotapp.com)：免費多語言塔羅牌占卜 PWA，支援 8 種語言、每日占卜、冥想音樂與月亮曆。支援離線、免註冊。
* [Calorías](https://raulseoanealvarez-collab.github.io/calorias-app/)：西班牙文隱私優先熱量與營養素追蹤器，支援條碼掃描（Open Food Facts）與 AI 照片分析。免帳號、無後端，資料留存於本機。
* [Bundle of Joy](https://app.bundleofjoy.love/)：共同寶寶紀錄工具，涵蓋餵奶、換尿布、用藥與成長紀錄，設定後支援離線記錄。
* [Ampsu](https://ampsu.eu/)：免費飲食與體重日記 PWA，內建歐洲商品條碼查詢、食譜與自適應熱量目標。
* [One Minute Magic](https://oneminutemagic.app)：附照片證明的 1 分鐘習慣追蹤器——60 秒計時器、允許宣告跳過日的誠實連續紀錄，以及附趨勢線的身體日誌。免費支援最多 3 個習慣，免帳號，紀錄留存於本機。
* [MELEK Move](https://move.melek.salon)：計步與探索遊戲，透過步行獎勵 MELEK 代幣。可安裝，早期測試版。
* [Daily Reveal](https://dailyreveal.app) - AI 驅動的互動式數位降臨曆與節日倒數 PWA。採用 Angular、Service Workers 與響應式多媒體門窗建構。
* [KJV](https://mydigitallavender.com/kjv)：對照閱讀《欽定版聖經》（KJV）與 Berean Standard 版本，並透過支援離線的間隔複習背誦經文。免帳號。
* [Fare](https://mydigitallavender.com/Fare)：記錄餐點並使用內建食物查詢功能查看當日熱量、蛋白質與膳食纖維，離線也能使用。免帳號。
* [MeetAndPlay](https://app.meetandplay.mx)：可安裝的網頁應用程式，用於尋找墨西哥的板式網球（Padel）、網球與匹克球場地及球友，支援 60 種語系。
* [60-Second Task Unfreezer](https://www.vagushq.com/apps/60s-task-unfreezer)：免費支援離線的 PWA，協助將艱鉅任務拆解為溫和的微步驟，適合應對 ADHD 癱瘓與自閉症慣性。
* [OrbHeaven](https://orbheaven.com/birth-chart)：透明呈現計算過程的免費星盤工具：採用公開天文引擎位置資料，並印出宮位系統與精確 UTC 時間。免帳號、可安裝。
* [Alve](https://alve.co)：免費引導式呼吸應用程式，提供 15 種由幾何動畫引導節奏的呼吸技巧與選配合成音效。免帳號、可安裝為 PWA。
* [VeloWorkout](https://veloworkout.com/)：結構化室內飛輪訓練計畫、課表建立器、支援藍牙智慧訓練台的 ERG 課程與訓練分析。可從瀏覽器安裝。
* [Moje Rute](https://mojerute.app/app/)：免費開源的騎車與健行 GPS 路線地圖與本機 GPX 熱度圖 PWA，具備 3D 地形方塊與飛越視角、ClimbPro 爬坡分級、離線支援與選配 Google 雲端硬碟／自架同步。
* [Emotional Intelligence Developer](https://emotionalintelligencedeveloper-glitch.github.io/mcn/Finding-Yourself-Gender-Identity-Reflection-Tool.html)：免費提供 27 種相互連結的身心健康與自我反思工具，涵蓋情緒智慧、個人成長、自我認同與日常挑戰。支援桌機與手機，無付費牆。
* [Wholesome Girlies](https://wholesomegirlies.xyz)：專為奈及利亞女性打造的健康應用程式與社群，涵蓋感情、生育、懷孕與產後照護，提供計算機、追蹤器、檢查清單與有出處的指南。可安裝，多數工具可離線且免費免註冊。
* [Yoga](https://vibeagentmaking.com/yoga/)：每次生成全新的 10–45 分鐘引導式瑜珈課程，附動畫姿勢、語音指導與輕柔音樂。免費、免帳號、可安裝，儲存後可離線使用。
* [Smooth Air](https://app.smoothair.app/?lang=en)：給容易緊張的飛行旅客的自助工具：依飛行階段解說客艙聲響、呼吸練習與 SOS 畫面。免帳號、無廣告、支援離線。
* [Panic Support](https://anotherpanicattack.web.app)：免費開源的恐慌與焦慮支援 PWA——恐慌模式、呼吸與接地練習、CBT 筆記與鄰近醫院查詢。免帳號，支援英文與孟加拉文。[GitHub](https://github.com/hasan2733/panic-support-website)
* [RELAE](https://lyrapower.github.io/bodymap/)：在從皮膚到骨骼分層的 3D 人體模型上標記疼痛位置，並產生一頁式就診摘要。免帳號、資料留存於瀏覽器。可安裝、支援離線、開源（AGPL-3.0）。
* [MójTrening](https://sellthenews.github.io/mojtrening/)：免費離線優先的健身追蹤 PWA，包含 38 種動作的 3D 動畫示範與肌群標示、互動式 360° 3D 肌肉恢復地圖、自訂課表、組間休息計時與身體圍度紀錄。無廣告，支援波蘭文與英文，開源（[AGPL-3.0](https://github.com/sellthenews/mojtrening)）。
* [Estrelu](https://estrelu.com/app)：溫和且離線優先的寶寶睡眠、餵奶、換尿布與 WHO 成長曲線追蹤器，提供夜間深色模式、7 種語言與一鍵產生兒科醫師摘要。
* [Tempo](https://jenyademchenko35-web.github.io/tempo-workout/)：離線居家訓練追蹤器，支援一鍵回合紀錄、休息計時器與每週課表，提供 7 種語言。免帳號。
* [QuietPace](https://pentlandlearning.com/quietpace/)：離線番茄鐘與專注計時器，無廣告、免帳號。
* [OpenStretch](https://www.cedricscheerlinck.com/openstretch/)：透過 3D 人物與自動切換計時器進行引導式伸展。自由選擇時間與身體部位。免費、開源、免帳號、支援離線。

### 新聞與資訊

* [Brutalist Hacker News](https://brutalisthackernews.com)：受粗獷主義網頁設計、賽博龐克、復古運算與 Y2K 美學啟發的 Hacker News 閱讀器。
* [ComputerBase](https://www.computerbase.de/)：德國 IT 新聞網站。
* [Qi Reader](https://www.qireader.com/)：現代化的網頁 RSS 閱讀器。
* [CurrentWeather](https://currentweather.org)：來自挪威氣象研究所（MET Norway）的即時天氣、逐時與 10 天預報，以及全球約 40,000 個地點的 1991–2020 氣候平均值。免帳號、可安裝。
* [Sillage](https://t3hj.github.io/Sillage/)：個人香水收藏與推薦應用程式——整理香水、追蹤噴灑紀錄，並依天氣、場合與活動取得推薦，支援離線。開源（[GitHub](https://github.com/t3hj/Sillage)）。
* [Noticias CapitalTorreon](https://noticias.capitaltorreon.com/)：以西班牙文解說新聞與研究論文。

### 購物與旅遊

* [Atlassio](https://atlassio.co.uk)：離線優先的申根 90/180 天簽證計算機與 3D 行程追蹤器。
* [Digikala](https://www.digikala.com/)：Digikala 網頁應用程式。
* [eSIM Compatibility Check](https://nxtlsim.github.io/esim-compatibility-check/)：免費可安裝且支援離線的工具，檢查手機、平板、筆電或路由器是否支援 eSIM，涵蓋 407 款經原廠驗證的機型（由 NXTL eSIM 提供）。
* [Google Maps](https://www.google.com/maps/)：線上地圖服務。
* [Housing Go](http://www.housing.com)：印度房地產平台。
* [Rolling Style](https://rollingstyle.org/)：以色列二手時尚市集（希伯來文）。免費刊登、零手續費；買家可直接透過 WhatsApp 聯繫賣家。
* [StoryRoute](https://storyroute.netlify.app)：AI 驅動的 GPS 語音導覽員，即時生成你周圍景點的語音解說。
* [trivago](https://www.trivago.com/)：飯店比價平台。
* [Uber Web](https://m.uber.com)：叫車服務網頁應用程式。
* [Versus](https://versus.com/en)：消費性電子產品比較與購物。
* [Zirvə](https://zirve-pro.netlify.app)：免費 GPS 海拔查詢工具——即時掌握你的精確海拔高度。免安裝、免註冊。
* [ShouldIO](https://shouldio.com/)：透過照片、連結或問題提供 AI 輔助日常決策建議，附上理由與替代方案。免費增值制；決策功能需網路連線。
* [Pedalah](https://pedalah.com/)：新加坡免費免登入單車路線規劃工具，支援環狀與爬坡路線、降雨預報、騎士興趣點與 34 條附 GPX 下載的精選路線。
* [Stopwatch Transit](https://transit.shivrajsinh.in)：涵蓋 6 國超過 120 個路網的公車、輕軌、火車與渡輪時刻表。
* [Dark Money](https://darkmoney.strangefawkes.com) - 在超過 200 家商店與在地商家享現金回饋，會員可獲得 70% 的佣金分潤。
* [Journeyfy](https://app.journeyfy.net/)：免費團體旅遊規劃工具，整合每日地圖、預訂資訊、共同分帳、投票與聊天室。
* [TrainPicker](https://app.trainpicker.quobit.es)：當西班牙已售罄的 Renfe 或 Ouigo 列車釋出座位時發送通知。

### 工具與公用程式

- [OmniTool Hub](https://omnitool.worldsneed.com/) - 50 多種隱私優先的開發者工具（PDF、JSON、加密、JWT），100% 於瀏覽器記憶體用戶端執行。（[原始碼](https://github.com/Ravik0892/Tools)）
* [2brew](https://2brew.github.io/)：手沖咖啡計時器 PWA。
* [A Box of Tools](https://abox.tools/)：35 款免費單一功能瀏覽器工具，涵蓋圖片、影片、音訊、PDF 與文字處理。全部於用戶端執行，檔案絕不上傳；每項工具皆可獨立安裝為 PWA 並離線運作。開源（MIT），支援 15 種語言。
* [AlarmDJ](https://alarmdj.com)：可播放 MP3 檔案或 YouTube 影片的線上鬧鐘。
* [Anonynote](https://anonynote.org)：筆記應用程式。
* [Anyfeat](https://anyfeat.com/)：涵蓋 PDF、圖片、影片、音訊、文字與開發者任務的免費線上工具。全部透過 WebAssembly 與 Web Workers 於用戶端執行，檔案絕不上傳，安裝後支援離線。閉源、免費使用。
* [Bangle.io](https://app.bangle.io)：本機優先的 Markdown 筆記 PWA，提供所見即所得（WYSIWYG）編輯且免帳號。
* [BulkPicTools](https://bulkpictools.com)：隱私優先、瀏覽器端批次圖片最佳化與編輯工具。
* [Calculator](https://calculator-app-tau.vercel.app/)：支援切換主題的計算機應用程式。
* [Calculora](https://calculora.net)：超過 259 種免費線上計算機 PWA，支援 21 種語言、深色模式、離線使用與免註冊。
* [ChipBreaker](https://chipbreaker.netlify.app/)：專為機械加工師設計的離線轉速進給與攻牙鑽孔計算機——8 款工廠工具，無需網路、免帳號、免訂閱。
* [Credit Freeze Letters](https://stepuplaw.com/credit-freeze-letter-generator)：產生美國三大徵信機構要求的郵寄信用凍結申請信（含監護人或授權代理人代為申請之受保護消費者凍結）。完全於瀏覽器離線運作，免帳號、不傳輸任何資料。
* [Emoji Log](https://emojilog.rosano.ca)：個人表情符號追蹤紀錄工具。
* [GIFResize](https://gifresize.com)：隱私優先的瀏覽器端 GIF 縮放與壓縮工具。於本機調整動畫 GIF 大小與容量——無需上傳、免註冊、可安裝、支援離線。
* [Google Drive](https://drive.google.com/)：雲端檔案儲存服務。
* [Google Photos](https://photos.google.com/)：相片管理服務。
* [GPA Calculator](https://gpacalculator.memorymaps.io/)：根據你輸入的 GPA 數值生成動態藝術圖。
* [GPA Calculator](https://gpacalculator.io)：大學 GPA 成績計算機。
* [gottrix](https://gottrix.app)：超過 500 種免費瀏覽器端 PDF、圖片、音訊與影片轉檔工具，皆透過 WebAssembly 於用戶端執行，首次造訪後支援離線，無需上傳。閉源、免費、支援 25 種以上語言。
* [IcyZip](https://icyzip.com/)：透過 QR Code 或連結配對兩個線上瀏覽器，免帳號、免 App 進行端對端加密即時文字與單檔（上限 25 MiB）傳輸。
* [MConverter](https://mconverter.eu)：線上檔案轉檔工具。
* [md2pdf](https://md2pdf.marcopontili.com)：撰寫 Markdown 並匯出 PDF。支援 GitHub 風格 Markdown、語法高亮與 Mermaid 圖表。支援離線，無需上傳。
* [Morse Code Translator](https://morsedecoder.com/)：摩斯密碼轉換工具。
* [Nanocell-csv](https://www.nanocell-csv.com/)：輕量級、跨平台的開源 CSV 檢視與編輯 PWA。
* [NO SUS](https://app.nosus.foo/)：傳送閱後即焚的筆記與檔案（最多 10 檔，合計上限 50 MB），於裝置端加密並將金鑰置於連結 `#` 之後，或建立附浮水印與檢視紀錄的連結；開啟連結者免帳號。可安裝、免費、閉源。
* [Notella](https://github.com/siddharthkp/notella)：純粹簡潔的筆記應用程式。
* [Nyxiontech PDF Tools](https://tools.nyxiontech.com)：免費開源的 PDF 與圖片工具包，包含 25 種工具（合併、拆分、遮蔽、簽署、填表、OCR 與去背）。靜態網站、無後端，全數透過 WebAssembly 於用戶端處理。可安裝並支援作業系統分享目標。AGPL-3.0，支援英文與波蘭文。
* [OmniConvert](https://tools.sagasu.art)：免費開源的檔案與單位換算器——94 種格式、345 個單位，100% 透過 WebAssembly 於用戶端執行。
* [Passky](https://vault.passky.org/)：免費開源的密碼管理器。
* [PasteePad](https://pasteepad.com/)：免費簡易的記事本應用程式。
* [PDFCraft](https://pdf-craft-vert.vercel.app/) - 100% 瀏覽器端 WebAssembly PDF 工作室，支援離線、電子簽名、壓縮、遮蔽且零雲端上傳。
* [PDFGem](https://pdfgem.io/)：免費瀏覽器端 PDF 工具——合併、拆分、壓縮、OCR、簽署與轉檔。全部透過 WebAssembly 於用戶端處理，初次載入後支援離線，提供 16 種語言。
* [PDFHANA](https://pdfhana.com/)：韓文 PDF 與檔案工具包，內含 64 種工具（含 HWP ↔ PDF、居民證號遮罩與圖片壓縮）。可安裝、支援離線，檔案留存於本機。
* [Pocket Devices](https://pocket-devices.com/)：隨身口袋工具，讓你隨時隨地順暢完成任務。
* [Pomotimer](https://pomotimer.com/)：番茄工作法計時器。
* [PPResume](https://ppresume.com/)：基於 LaTeX 的履歷產生器。
* [QR Code Crafter](https://qrcodecrafter.com/)：重視隱私的 QR Code 產生器，支援網址、文字、Wi-Fi、電郵、電話與簡訊，首次造訪後可離線運作並匯出 SVG 與 PNG。
* [QR Code Generator](https://qr-code-generator.now.sh)：建立自訂 QR Code。
* [QR Code Scanner](https://qrcodescan.in/)：掃描 QR Code。
* [RealtimeClipboard](https://realtimeclipboard.com/)：裝置間端對端加密剪貼簿同步——在兩台裝置輸入相同的短金鑰即可，免帳號。檔案透過 WebRTC 點對點傳輸。開源（MIT）。
* [RedactPal](https://redactpal.com)：離線遮蔽截圖、PDF 與文字中的個資；自動偵測電子郵件、卡號與 API 金鑰並以實心方塊覆蓋。
* [Remember](https://paulhoughton.github.io/remember/)：基於地理位置的提醒工具。
* [Resume Nation](https://resume-nation.github.io)：履歷製作工具。
* [SafeUnfollow](https://safeunfollow.app)：透過 Meta 官方匯出的資料檔查看誰取消追蹤你的 Instagram——免登入、免上傳，ZIP 於瀏覽器解析並存於 IndexedDB。開源（MIT）、10 種語言；免費，另提供選配的一次性付費結果匯出。
* [Slay PDF](https://slaypdf.com/)：免費本機 PDF 編輯器，於瀏覽器中拆分、合併、簽署、調整尺寸、海報分割與編輯 PDF。
* [Stayput](https://stayput.dev/)：免費開源（MIT）的圖片、PDF、音訊與影片工具，於瀏覽器執行不上傳檔案。免帳號、可安裝，首次造訪後支援離線（AI 模型工具需先連線執行一次）。
* [Super Productivity](https://app.super-productivity.com)：開源待辦事項與時間追蹤工具，支援時間箱（Timeboxing）與 Jira/GitHub/GitLab 整合。
* [Tablesmit](https://tablesmit.com)：適合分析寫作的極簡表格建構器，完整控制表頭、格式並匯出 PDF、Excel、CSV、LaTeX、Markdown 與 PNG。支援離線 PWA。
* [Tool Kumar](https://tools.vikasmaur.com/)：免費瀏覽器端 JSON 檢視器、格式化器、轉換器與 JSON 轉型別產生器，支援離線。
* [TaleForge](https://www.tale-forge.com/)：創意寫作 PWA，內建書籍、漫畫與劇本編輯器。透過 Service Worker 快取支援離線。
* [ThreadPage](https://thread.page/)：每個專案一個討論串的可安裝筆記應用程式。免帳號支援離線，筆記留存於瀏覽器中。
* [ThreeFour](https://threefour.app)：一步一步執行多步驟程序，即使隔了好幾天也能記住上次停在哪裡。支援線性或分支流程。離線運作、免帳號、資料留存於本機，免費。
* [tingdo](https://web.tingdo.app)：以「下一步行動」而非假截止日期為核心的 GTD 任務管理器。依情境分類任務並每週檢視。
* [Todoly](https://t4p4n.github.io/todoly/)：簡易待辦事項 PWA。
* [ToolKnit](https://toolknit.com/)：可安裝的 PDF、圖片、音訊、影片與文字工具箱，提供瀏覽器本機公用程式與已快取頁面的離線存取。
* [UniStyle](https://unistyle.io)：將純文字轉為 20 多種 Unicode 樣式（粗體、斜體、草寫、等寬），可貼於任何不支援 Markdown 的地方。免費、免註冊，可安裝於桌機與 Android。
* [Vellum](https://vellumpdf.ch/en)：免費 PDF 工具——合併、拆分、壓縮、OCR、簽署、遮蔽——全數透過 WebAssembly 於用戶端執行。不上傳、免帳號，首次造訪後離線運作。MIT 授權引擎，支援 4 種語言。
* [Vizua](https://vizua.io/)：免費瀏覽器端圖片工具——壓縮、縮放、轉檔（WebP、AVIF、PNG、JPEG）、去背、放大與 OCR。共 91 種工具，皆透過 WebAssembly 於用戶端執行，支援 16 種語言。
* [Wormhole](https://wormhole.app/)：端對端加密分享檔案。
* [Yumeboard](https://app.yumeboard.com)：在備用螢幕網格上自由排列小工具——時鐘、天氣、計時器、番茄鐘、待辦清單、筆記、每日照片與環境音混音器。可安裝至主畫面或桌面。
* [ztable.io](https://ztable.io/)：Z 分數表查詢與 Z 值計算機。
* [FindUpApp](https://findupapp.com) - iOS 與 Android 應用程式探索引擎與目錄，支援即時提交商店網址。
* [PDF Mavericks](https://pdfmavericks.com/)：免費瀏覽器本機 PDF 工具包——壓縮、合併、拆分、簽署、加浮水印、遮蔽與轉檔。完全透過 PDF.js 於 JavaScript 執行，檔案不上傳至任何伺服器。
* [AccuPDF](https://accupdf.com/)：免費瀏覽器端 PDF 套件——合併、拆分、壓縮、OCR、轉檔、填表與遮蔽。全部於用戶端處理，檔案絕不離開裝置；可安裝且載入後支援離線。
* [Focus Flow](https://focusflow.ink)：本機優先的番茄鐘計時器，結合程序式環境音景、專注目標與私密進度追蹤。完全離線、零追蹤、免註冊。[GitHub](https://github.com/w3ziqv/focus-flow)
* [FreeBookConvert](https://freebookconvert.com)：支援離線的電子書、PDF、HEIC 與圖片轉檔工具，附帶本機端有聲書工具。檔案絕不離開瀏覽器。[GitHub](https://github.com/andrewnakas/freebookconvert)
* [Markdown Preview](https://mdpreview.jignesh.dev/)：免費私密的即時 Markdown 編輯器，支援 KaTeX 數學公式、Mermaid 圖表、語法高亮與簡報模式。免帳號、支援離線、可安裝。
* [GetAskAI](https://getaskai.com/)：可安裝於桌機與手機主畫面的 AI 助理：支援打字或語音提問，取得附編號引註的網路來源解答，或分析 PDF 與圖片。免費（含廣告）、免註冊，需連線使用。
* [Fizzdoc](https://fizzdoc.com)：可安裝的 PDF、圖片與音訊工具，於本機處理檔案而不上傳；多數工具首次造訪後即可離線運作。
* [ETeext](https://app.eteext.com/en/)：花體文字編輯器：將純文字轉換為 Unicode 樣式（粗體、斜體、手寫體等），可用於自介、貼文與訊息，並保留重音符號。支援離線、無廣告、免帳號，13 種語言。
* [4Dev.Net](https://4dev.net/)：可安裝的超過 160 種瀏覽器端轉檔與開發者工具集：MOV 轉 MP4、HEIC 轉 JPG、PDF 轉 Word、JSON、YAML、Regex、JWT。於本機處理，免註冊，12 種語言。
* [TimerKit](https://timerkit.app/)：計時器、碼表與運動間歇計時，內建超過 40 種程式繪製錶面與透過 Web Audio API 合成的鬧鈴。支援離線、無廣告、免帳號。
* [Drop & Clean](https://dropcleandone.com/)：100% 瀏覽器端私密媒體套件，提供 48kHz 音訊降噪、影片重封裝、PDF 遮蔽與證件照製作，零伺服器上傳。
* [Sarala](https://web.sarala.solancer.com)：開源所見即所得 Markdown 編輯器，支援離線、免帳號、無伺服器。
* [Clipboard Share](https://www.clipboardapp.org)：免費開源可安裝的 PWA，透過瀏覽器在相同 Wi-Fi 裝置間分享文字與檔案（單檔上限 5 GB），免註冊，另可選配單檔密碼鎖。
* [UniDoc Encrypt](https://unidocapp.com/web_encrypt/)：100% 用戶端、零知識瀏覽器與離線 PWA 檔案及資料夾加密工具，採用 AES-256-GCM 與 OPFS 串流。閉源、免費使用。
* [Twig](https://www.twigcards.com/)：將想法、專案與任務拆解為分支卡片；每個分支會顯示下一步與進度。提供大綱、畫布與看板檢視。支援離線、免帳號、免費。
* [Eirle Notes](https://eirle.me/)：免費可安裝的瀏覽器記事本，含本機筆記、檢查清單與便利貼；設定後支援離線，可手動匯出/匯入日記且免帳號。
* [PDkef](https://pdkef.com/)：免費開源的瀏覽器端 PDF 工具：簽署（20 種語言，含 RTL）、遮蔽、合併、拆分、壓縮至指定大小與掃描轉 PDF。檔案留存本機，開啟過一次後即可離線，免帳號（MIT）。
* [FilesProcess](https://filesprocess.com)：可安裝 PWA，內建 180 多種 PDF、圖片、音訊與影片工具，全部於本機執行不上傳，首次造訪後支援離線。
* [Focus 100](https://focus100.app/go/web)：內建 AI 助理的待辦事項清單；可打字或口說建立附截止日期的任務。免費、免帳號，任務留存於本機。
* [pdfmoo](https://pdfmoo.com/)：37 種免費 PDF 工具——合併、壓縮至指定大小、拆分、PDF 轉 Word/Excel、簽署、遮蔽、OCR 與加密。於瀏覽器本機處理絕不上傳；無限制、無浮水印、免註冊；首次造訪後支援離線。超大檔案取決於裝置記憶體。
* [PDFSherpa](https://pdfsherpa.com/)：免費開源（AGPL-3.0）的 PDF 與圖片工具包，完全於瀏覽器中執行。壓縮、合併、拆分、簽署與遮蔽；檔案不離開裝置，並可作為離線 PWA 使用。
* [goodbye.bg](https://goodbye.bg/)：在瀏覽器中移除圖片背景；模型於本機運作且支援離線。免費、免帳號、開源。
* [Picproved](https://picproved.com/)：依各國官方規範檢查護照、簽證與證件照。使用 MediaPipe 於本機進行臉部檢查，照片絕不上傳。支援離線與 20 種語言。
* [FormatBay](https://formatbay.com)：支援離線的私密檔案工具：HEIC 轉檔、壓縮圖片與影片、編輯與簽署 PDF。於裝置本機處理。
* [DocLoom](https://mojtabahasani.github.io/DocLoom/)：免費開源（MIT）的 Markdown 與雙向文字（LTR/RTL）文件工作室，可編譯為單檔 HTML、用戶端 DOCX 與 PDF，內建純 JS 舊版 `.xls`、`.xlsx`、CSV 與 FastReport 解析器。支援離線、免帳號，檔案留存本機。[GitHub](https://github.com/mojtabahasani/DocLoom)
* [LocalFileKit](https://www.getlocalfilekit.com/)：免費瀏覽器端圖片、影音與 PDF 工具：壓縮/縮放/轉檔圖片、擷取音訊或影片轉 MP3/GIF、合併與拆分 PDF。檔案於本機處理不上傳，免註冊、可安裝。閉源、免費（含廣告）。
* [TryDocsy](https://trydocsy.com/)：可安裝的 PDF、圖片與檔案轉換工具組，並提供印度考試表單專屬的照片與簽名預設尺寸。檔案於本機處理不上傳；連線使用一次後即可離線。閉源、免費。
* [PdfWord](https://pdfwordtools.pages.dev)：61 種 100% 於瀏覽器執行的免費 PDF 工具，免註冊、無浮水印。
* [Binary Converter](https://binaryconverter.org)：快速的用戶端進位系統、BCD、ASCII 與基底轉換工具套件。
* [VeilPress](https://lukaslabs.top/veilpress/app)：離線鑑識級 PDF 遮蔽、自架 WASM OCR、自動 PII 清除、零外洩驗證與 Bates 證物封包工作室，完全於瀏覽器執行，無上傳免註冊。免費增值制（5 頁以內永久免費且無浮水印），閉源。
* [SafeOS Guardian](https://safeos.sh/)：將舊手機、平板或筆電變為瀏覽器端的動作與聲音偵測警報器；可安裝為 PWA，造訪儲存後即可離線運作。開源（MIT）。
* [Privacy Kit](https://privacykit.site/)：免費瀏覽器端 PDF、照片、影片、證件照與 QR Code 工具。檔案於用戶端處理絕不上傳；可安裝、免帳號。閉源、免費。
* [Fogata](https://fogata.party/)：短暫房間內的點對點檔案與文字分享，透過 WebRTC 端對端加密，免帳號。可安裝並由 Service Worker 快取應用程式外殼，但建立房間需連線。
* [Fileswich](https://fileswich.com/)：119 種免費 PDF、圖片、文件、音訊與影片工具，於本機處理絕不上傳。首次載入各工具需網路連線，安裝快取後即可離線運作。
* [BlindVault](https://blindvault.allisson.dev)：本機優先的端對端加密保險庫，可儲存密碼、2FA 驗證碼、Passkeys 與檔案。免帳號、無伺服器、支援離線，裝置間採點對點同步。[GitHub](https://github.com/allisson/blindvault)
* [Pocket Tools](https://pockettools.in/apps/everyday/)：兩款可安裝 PWA 中收錄 63 種免費 PDF、照片、日常數學與開發者工具。於本機處理不上傳，支援離線。（[原始碼](https://github.com/infasmuhammed/Pocket-Tools)）
* [ThumbsPDF](https://thumbspdf.com/)：於本機執行的免費 PDF 工具：合併、壓縮、拆分、簽署、遮蔽、OCR、翻譯，以及與 Office 格式互轉。免帳號、無浮水印、可安裝，支援 14 種語言。
* [ThumbsPhoto](https://thumbsphoto.com/)：於本機執行的免費照片工具：去背、壓縮、縮放、轉檔、裁切、放大與圖轉文。免帳號、無浮水印、可安裝；AI 工具下載模型後可離線運作。
* [FlyTool](https://impatrick.blog/FlyTool/) - 網頁版無人機氣象與飛行規劃工具，提供依高度區分的風速預報、GNSS 預測、Kp 指數與空域地圖。
* [useSignal](https://www.usesignal.dev/)：免費瀏覽器端 PDF、圖片、螢幕與語音錄製及 JSON 工具。多數工具於本機執行，檔案不上傳。可安裝、免帳號。
* [TinyBench.Tools](https://tinybench.tools/)：107 種瀏覽器工具，涵蓋 PDF、圖片、媒體、程式碼、文字與本機 AI（語音轉錄、OCR、去背）。檔案留存於裝置，免帳號，多數工具造訪一次後可離線；可安裝並支援 Docker 自架。原始碼公開（FSL-1.1-ALv2）。（[原始碼](https://github.com/techeretic/TinyBench.Tools)）
* [TodayTally.com](https://todaytally.com/)：免費日常工具：國定假日、祈禱時間、世界時鐘、黃金與匯率，以及照片與 PDF 工具。免帳號，支援 10 種語言。
* [Piclabs](https://piclabs.app)：免費的單一功能瀏覽器端 PDF、圖片與文字工具。免帳號，支援手機與安裝至主畫面。
* [EvenThen](https://eventhen.app)：專為拖延的任務設計。會先詢問讓你難以開始的原因，協助你挑選一個小小的第一步，並啟動兩分鐘計時器。支援離線、免帳號，歷史紀錄留存本機。閉源、免費。
* [File Manager Toolkit](https://filemanagertoolkit.com/)：免費可安裝的 PDF 與檔案工具（PDF 轉 Word、合併、拆分、OCR、批次重新命名、檔案轉 Excel），於本機執行不上傳，免註冊，支援英文與阿拉伯文。
* [PaperTape](https://papertape.org/)：免費 100% 用戶端瀏覽器工具，涵蓋 PDF、圖片、音訊、影片與開發者工具，零伺服器上傳。可安裝 PWA 並支援離線。
* [DocFix](https://docfix-studio.vercel.app)：100% 本機、支援離線的文件工作室 PWA，搭載自架 Tesseract.js WASM OCR、離線 Word（`.docx`）與 Excel（`.xlsx`）轉換器、掃描自動去變形、校驗碼驗證的個資遮蔽與多頁 PDF 工具——無後端、零上傳，支援 PWA 檔案處理與 Android 分享目標。開源（MIT），支援英文與土耳其文。（[原始碼](https://github.com/strangerforge/docfix)）
* [Toolvin](https://toolvin.com/)：844 種免費瀏覽器工具，涵蓋 PDF、圖片、影片、音訊、文字、轉檔與計算機。全數於用戶端執行絕不上傳；可安裝為 PWA 並離線運作。閉源、免費。
* [Vemza](https://vemza.app)：快速的 Markdown 筆記 PWA，具備本機筆記快取、即時模糊搜尋、扁平分類、內建行事曆，並可一鍵發布為乾淨且 SEO 友善的網頁。
* [OpenSCQ30 Web](https://shunichi19990314-oss.github.io/openscq30-web/)：完全在瀏覽器透過藍牙 RFCOMM 的 Web Serial 設定你的耳機（EQ、降噪、觸控、多點連線）。免安裝、無後端。（[原始碼](https://github.com/shunichi19990314-oss/openscq30-web)）
* [Taskmura](https://taskmura.com/)：遊戲化的待辦清單與習慣追蹤器，完成真實任務即可建造中世紀島嶼村莊。支援優先級、難度、子任務、標籤與每日儀式；賺取金幣與經驗值建造資源建築。可訪客遊玩免電郵、可安裝，支援 5 種語言。免費、無廣告、無追蹤。
* [Sailplan](https://sailplan.net)：免費全球航海航線規劃器，提供離線海圖、用戶端 Rust/WASM 氣象導航、錨地避風評分、GPX 檢視器，以及支援 8 種語言的 118 條精選航線。
* [Universal Media Downloader](https://umd.designoasisco.com/tools)：105 種免費瀏覽器端音訊、影片、圖片與 PDF 工具——於本機轉檔、編輯與壓縮，不上傳、免帳號。可安裝，首次造訪後支援離線。免費、閉源。
* [PaneTool](https://panetool.com)：免費 MIT 開源的 329 種瀏覽器工具套件（PDF、圖片、影片、JSON 與開發者任務），於瀏覽器本機處理。支援 ⌘V 貼上或拖放，可安裝為 PWA，並內建 AirPane 裝置間點對點傳檔。
* [Kintsugi](https://kintsugi.realsabbir.dev)：在自己的裝置上修復老照片。支援裂痕修復、人臉修正、放大與上色。首次下載後可離線運作。免費、免帳號、開源。（[原始碼](https://github.com/sabbir-being/kintsugi)）
* [Swapshot](https://devx-rgb-cmd.github.io/swapshot/)：以相符字型將截圖中的電郵、姓名、金鑰與數字替換為假資料。開源（MIT）、不上傳，使用一次後支援離線。
* [Portolea](https://portolea.com/en/)：免費全球錨地、港口與遊艇碼頭指南，提供依風向區分的避風資訊、設施服務與通關說明。
* [PasteHub](https://www.defu5.top/)：可安裝的跨裝置剪貼簿，透過 QR Code、連結或 6 碼代碼傳送文字或圖片；免註冊，傳輸於 10 分鐘後過期，支援 12 種語言。
* [StormOrbit](https://stormorbit.runlocaltools.com/)：瀏覽器本機 SWPPP 與建築工地雨水檢查報告建立器，內建 BMP 檢查清單、洩漏與訓練區塊、照片日誌與 PDF 匯出。可安裝，首次造訪後支援離線；免帳號，檔案留存本機。核心功能免費，選配 Pro 授權。
* [Cvil calculators](https://cvil.nl/calculators/)：免費歐盟建築規範（Eurocode）計算機，涵蓋風力、載重組合、梁與混凝土斷面（附荷蘭國家附錄）；每項結果均顯示條款、公式與計算數字。測試版、可安裝、免帳號，計算需連線。
* [file.tc](https://www.file.tc/)：透過短代碼或 QR Code 在兩個瀏覽器之間進行端對端加密、點對點的檔案、文字與連結傳輸。傳送文字與連結免帳號。
* [Lunira](https://lunira.app/map/)：攝影師專屬光影規劃器：在 2D 與 3D 地圖上檢視太陽、月亮、銀河及建築物、樹木與山脈的陰影。閉源、免費增值制：當日日照與陰影免費，其餘功能採一次性付費。
* [RollDue](https://thamaraiselvans2005.github.io/RollDue/)：依照出發時間規劃團體合照並追蹤誰拍了哪張照片，設定後離線也能使用。（[原始碼](https://github.com/ThamaraiselvanS2005/RollDue)）
* [Just QR](https://qr.open-waqf.org)：製作永不過期的靜態 QR Code，支援連結、Wi-Fi、聯絡人等。支援離線、免帳號、無廣告。
* [ABR Offline Converter](https://convert.abdell.dev/)：轉檔圖片、影片、音訊、文件、電子書與字型。檔案於本機處理且支援離線。免費、免帳號。
* [OCR Web](https://ocr.abdell.dev/)：在瀏覽器中從圖片與最多 100 頁的 PDF 擷取文字，並標示不確定的文字行供覆核。檔案不上傳。免費、免帳號。
* [Dropify](https://app.dropify.cloud)：當官方藝人或品牌商店補貨或發售新品時，數秒內發送通知。每個品牌均提供免費商店。
* [OnceBins](https://oncebins.xiaomidi.fun/)：離線優先的 QR 收納箱與小型企業庫存管理 PWA，採用 IndexedDB 儲存，支援相機掃碼與可列印的 Avery 5160（30 格）／4×6 熱感標籤紙 PDF。首次載入後可離線免帳號；免費支援最多 25 件物品與 3 個收納箱，選配一次性 US$39 解鎖 Pro。
* [Jom Niaga! Stall & Kira Baki Kit](https://cydiz.github.io/jomniaga-stall-kit/)：馬來西亞令吉／仙離線找零訓練器（kira baki）、RM100 班次損益與耗損規劃器，以及《Jom Niaga! Pasar Malam Simulator》的 8 攤位參考指南。支援離線、開源（MIT）。
* [InstantPDF](https://www.instantpdf.net/)：免費免帳號、無浮水印的 PDF 與 Office 工具套件。12 項核心工具於瀏覽器本機處理不上傳；5 項 Office 轉檔與 1 項掃描 PDF OCR 工具則使用完成後即刪除檔案的隔離暫存伺服器任務。
* [LocalPDF Studio](https://pentlandlearning.com/localpdf/)：離線優先的 PDF 工具，於瀏覽器中合併、拆分、壓縮、旋轉與簽署檔案，無需上傳。
* [ConvertEasy PDF Editor](https://pdf-editor.converteasy.online/)：21 種免費免帳號 PDF 工具。其中 18 種於瀏覽器執行且安裝後可離線，檔案留存本機；另外 3 種使用伺服器處理。

### 其他

* [abc.xyz](https://abc.xyz)：Alphabet 官方網站。
* [Avain.app](https://avain.app)：Avain。
* [Chrome Developer Summit](https://developers.google.com/)：Google Developers。
* [Closerintime](https://closerinti.me)：#closerintime。
* [Etch](https://etch.co)：小型設計師與開發者團隊。

## 教學

* [使用 Vue.js 打造即時 PWA（Build a realtime PWA using Vue.js）](https://pusher.com/tutorials/pwa-vuejs)
* [使用 React 打造即時 PWA（Build a realtime PWA with React）](https://pusher.com/tutorials/pwa-react)
* [漸進式網頁應用程式入門（Getting started with Progressive Web Apps）](https://addyosmani.com/blog/getting-started-with-progressive-web-apps/) — 作者：[@addyosmani](https://twitter.com/addyosmani)
* [Google Developers - Progressive Web Apps](https://developers.google.com/web/progressive-web-apps)
* [Google-Udacity 漸進式網頁應用程式簡介課程](https://udacity.com/course/intro-to-progressive-web-apps--ud811/)
* [漸進式網頁應用程式簡介（Introduction to progressive web apps）](https://blog.pusher.com/introduction-progressive-web-apps/)
* [使用 React.js 開發 PWA - 4 篇系列文章](https://medium.com/@addyosmani/progressive-web-apps-with-react-js-part-i-introduction-50679aef2b12#.ly1xiybxd) — 作者：[@addyosmani](https://twitter.com/addyosmani)
* [將現有網站改造成漸進式網頁應用程式](https://www.sitepoint.com/retrofit-your-website-as-a-progressive-web-app/)
* [TutorialSearch](https://tutorialsearch.io/browse/web-development) - 免費跨平台教學搜尋引擎，索引超過 50,000 堂來自 Udemy、Skillshare、Pluralsight 等主要學習平台的課程，橫跨 45 個以上類別。
* [What PWA Can Do Today](https://whatpwacando.today/)：展示當今漸進式網頁應用程式能做到的所有功能。
* [結合 Service Worker 的網頁簡訊收件匣：推播通知](https://www.twilio.com/blog/2016/02/web-powered-sms-inbox-with-service-worker-push-notifications.html)

## 文章

### 入門與簡介

* [漸進式網頁應用程式與前端網頁初學者指南](https://hackernoon.com/a-beginners-guide-to-progressive-web-apps-the-frontend-web-424b6d697e35)
* [漸進式網頁應用程式會是未來嗎？](http://developer.telerik.com/featured/are-progressive-web-apps-future/)
* [漸進式網頁應用程式簡介與範例](https://www.loginradius.com/engineering/blog/introduction-to-progressive-web-apps/)
* [漸進式網頁應用程式入門（dev.to）](https://dev.to/sudhakar3697/intro-to-progressive-web-apps-34oo)
* [漸進式網頁應用程式已超越原生安裝模式……但挑戰仍在](http://softwareas.com/progressive-web-apps-have-leapfrogged-the-native-install-model-but-challenges-remain/)
* [漸進式網頁應用程式對網頁的意義](http://developer.telerik.com/featured/what-progressive-web-apps-mean-for-the-web/)
* [SPA 與 PWA：真正的差異是什麼？](https://vuetelemetry.com/articles/spa-vs-pwa)

### 案例研究與實際應用

* [Tinder 漸進式網頁應用程式效能案例研究](https://medium.com/@addyosmani/a-tinder-progressive-web-app-performance-case-study-78919d98ece0)
* [從 Electron 轉向漸進式網頁應用程式](https://mjswensen.com/blog/2019/03/23/from-electron-to-progressive-web-app/)
* [我如何打造 Progressive Beer App](https://deanhume.com/Home/BlogPost/how-i-built-a-progressive-beer-app/10148)
* [我如何將自己的部落格打造成漸進式網頁應用程式](https://alexjoverm.github.io/2017/08/07/How-I-made-a-Progressive-Web-App-out-of-my-Blog/)
* [我們如何讓網站實現離線優先](https://blog.skcript.com/svr/offline-is-the-new-online/)
* [介紹 Pokedex.org：給寶可夢粉絲的漸進式網頁應用程式](http://www.pocketjavascript.com/blog/2015/11/23/introducing-pokedex-org)
* [快速遷移至漸進式網頁應用程式（Housing.com）](https://medium.com/engineering-housing/progressing-mobile-web-fac3efb8b454)

### 效能與最佳化

* [FLIP 動畫技巧](https://aerotwist.com/blog/flip-your-animations/)
* [IndexedDB、WebSQL、LocalStorage——哪個會阻塞 DOM？](https://nolanlawson.com/2015/09/29/indexeddb-websql-localstorage-what-blocks-the-dom/)
* [PWA 效能最佳化](https://speedcurve.com/blog/pwa-performance/)
* [網頁應用程式的「探索難題」](https://remysharp.com/2016/04/11/the-webapp-discovery-problem)

### 技術指南與深度解析

* [快速開發 PWA 的全端解決方案](https://medium.zenika.com/a-full-stack-solution-for-fast-pwa-development-937288b055b8)
* [如何使用 HTML、CSS 與 JavaScript 從頭打造 PWA](https://www.freecodecamp.org/news/build-a-pwa-from-scratch-with-html-css-and-javascript/)
* [在 Android 版 Chrome 中透過 WebApp Manifest 實現可安裝網頁應用程式](https://developers.google.com/web/updates/2014/11/Support-for-installable-web-apps-with-webapp-manifest-in-chrome-38-for-Android)
* [將漸進式網頁應用程式深度整合至 Android](https://blog.chromium.org/2017/02/integrating-progressive-web-apps-deeply.html)
* [Service Worker 準備好了嗎？](https://jakearchibald.github.io/isserviceworkerready/)
* [OpenPWA](https://openpwa.net/)：有來源佐證的 PWA 能力參考庫，提供各功能瀏覽器支援表、依國家加權的觸及率，以及 CC BY 4.0 相容性資料集（JSON API）。
* [PWA - 電子商務比較表](https://docs.google.com/spreadsheets/d/1nx5jcHa6reIH20q20uDnZLQNjuK2ohk-HmQ09hy9NCE/edit#gid=0)
* [Service Worker - 網頁平台的革命](https://ponyfoo.com/articles/serviceworker-revolution)
* [Service Workers：使用 WebP 圖片實現動態響應式影像](http://deanhume.com/Home/BlogPost/service-workers--dynamic-responsive-images-using-webp-images/10132/)
* [在 Android 版 Chrome 39 中支援 theme-color](https://developers.google.com/web/updates/2014/11/Support-for-theme-color-in-Chrome-39-for-Android)
* [漸進式網頁應用程式的建構區塊](https://www.smashingmagazine.com/2016/09/the-building-blocks-of-progressive-web-apps/)
* [iPhone 與 iPad 上的 Web 推播](https://signops.dev/blog/web-push-ios/)：iOS 16.4+ 啟用 Web 推播的必要條件：加入主畫面、standalone Manifest，以及由點擊動作觸發權限提示。
* [你忽略了伺服器端渲染 JavaScript 應用程式的重點](http://tomdale.net/2015/02/youre-missing-the-point-of-server-side-rendered-javascript-apps/)
* [IndexedDB 詳解：離線 PWA 的瀏覽器資料庫](https://html5advent.com/guides/indexeddb)：說明 `onupgradeneeded` 的運作方式、為何交易會自動關閉、索引的用途，以及何時應選擇它而非 localStorage。

## 影片

### Google I/O

* [AMP + 漸進式網頁應用程式：快速啟動、持續互動 - Google I/O 2016](https://www.youtube.com/watch?v=a5X_Ot-R6lo)
* [Angular 2 與漸進式網頁應用程式 - Google I/O 2016](https://www.youtube.com/watch?v=vAb-2d1vcg8)
* [為數十億網頁使用者而建構 - Google I/O 2016](https://www.youtube.com/watch?v=E6hGubMkNfM)
* [打造 Google I/O 網頁應用程式：在 Google.com 推出 PWA - Google I/O 2016](https://www.youtube.com/watch?v=__KvYxcIIm8)
* [快速且具韌性的網頁應用程式：工具與技巧 - Google I/O 2016](https://www.youtube.com/watch?v=aqvz5Oqs238)
* [與 PWA 團隊爐邊對談 - Google I/O 2016](https://www.youtube.com/watch?v=Sy4oH8JZuJQ)
* [邁向更大螢幕：PWA 登陸桌面與 Chrome OS（Google I/O ’19）](https://www.youtube.com/watch?v=2KhRmFHLuhE)
* [打造優質 PWA 的強大函式庫與工具 - Google I/O 2016](https://www.youtube.com/watch?v=Use459WBeWc)
* [Houdini：揭開 CSS 未來的面紗 - Google I/O 2016](https://www.youtube.com/watch?v=sE3ttkP15f8)
* [瞬間載入：打造離線優先的 PWA - Google I/O 2016](https://www.youtube.com/watch?v=cmGr0RszHc8)
* [Polymer 與 PWA：建構現代網頁 - Google I/O 2016](https://www.youtube.com/watch?v=fFF2Yup2dMM)
* [漸進式、高效能、Polymer：三選三 - Google I/O 2016](https://www.youtube.com/watch?v=J4i0xJnQUzU)
* [跨所有框架的漸進式網頁應用程式 - Google I/O 2016](https://www.youtube.com/watch?v=srdKq0DckXQ)
* [Firebase 上的漸進式網頁應用程式 - Google I/O 2016](https://www.youtube.com/watch?v=SobXoh4rb58)
* [PWA Starter Kit：用 Web Components 打造快速且可擴充的現代應用程式（Google I/O '18）](https://www.youtube.com/watch?v=we3lLo-UFtk)
* [搜尋與行動內容生態系 - Google I/O 2016](https://www.youtube.com/watch?v=xeGzQhAU2XI)
* [Facebook 與 Flipkart 的大規模 Service Worker 實踐 - Google I/O 2016](https://www.youtube.com/watch?v=fGTUIlEM0m8)
* [行動網頁：現況總覽 - Google I/O 2016](https://www.youtube.com/watch?v=0SSI8liELJU)
* [解鎖網頁的新能力（Google I/O ’19）](https://www.youtube.com/watch?v=GSiUzuB-PoI)
* [V8、現代 JavaScript 與未來展望 - Google I/O 2016](https://www.youtube.com/watch?v=N1swY14jiKc)
* [你究竟是誰：更安全方便的網頁登入機制 - Google I/O 2016](https://www.youtube.com/watch?v=MnvUlGFb3GQ)

### Progressive Web App Summit 2016

* [為數十億使用者建構（PWA Summit 2016）](https://www.youtube.com/watch?v=Vmg1ECC2r2Q&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=20)
* [透過推播通知深化互動（PWA Summit 2016）](https://www.youtube.com/watch?v=Zq-tRtBN3ws&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=9)
* [瞬間載入與離線優先（PWA Summit 2016）](https://www.youtube.com/watch?v=qDJAz3IIq18&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=3)
* [透過 HTTP/2 實現瞬間載入（PWA Summit 2016）](https://www.youtube.com/watch?v=G62aCRIlONU&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=7)
* [Konga 案例分享（PWA Summit 2016）](https://www.youtube.com/watch?v=GNbVdPi24gg&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=26)
* [破解 HTTPS 迷思（PWA Summit 2016）](https://www.youtube.com/watch?v=e6DUrH56g14&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=5)
* [開幕主題演講（PWA Summit 2016）](https://www.youtube.com/watch?v=9Jef9IluQw0&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=1)
* [在各種情境下的漸進式網頁應用程式（PWA Summit 2016）](https://www.youtube.com/watch?v=8dr_IUGwsO0&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=13)
* [實踐 PWA 中的「漸進式」精神（PWA Summit 2016）](https://www.youtube.com/watch?v=zHNYFUhVzgw&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=15)
* [Samsung Internet 對漸進式網頁應用程式的承諾（PWA Summit 2016）](https://www.youtube.com/watch?v=4_qhu-4EQGA&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=27)
* [高峰會報導：用 PWA 為數十億使用者建構（PWA Summit 2016）](https://www.youtube.com/watch?v=kxE4bLSC-xw&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=18)
* [高峰會報導：訪問 Paul Lewis 與 Jake Archibald（PWA Summit 2016）](https://www.youtube.com/watch?v=TVolBgyaiTQ&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=4)
* [高峰會報導：大規模打造無障礙 PWA（PWA Summit 2016）](https://www.youtube.com/watch?v=1qqZIeQNuxE&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=14)
* [高峰會報導：適合各種場合的 PWA（PWA Summit 2016）](https://www.youtube.com/watch?v=oKQpfevHHUY&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=12)
* [高峰會報導：觸及、獲客與轉換率（PWA Summit 2016）](https://www.youtube.com/watch?v=Vou8NruMyWA&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=16)
* [高峰會報導：與 Emily Schechter 談 HTTPS（PWA Summit 2016）](https://www.youtube.com/watch?v=U638eR0ltUo&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=6)
* [高峰會報導：網頁開發者齊聚！（PWA Summit 2016）](https://www.youtube.com/watch?v=y-E-z6XVKGI&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=2)
* [高峰會報導：我該了解哪些 HTTP/2 知識？（PWA Summit 2016）](https://www.youtube.com/watch?v=w--PU4HO9SM&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=10)
* [高峰會報導：為什麼叫漸進式網頁應用程式？（PWA Summit 2016）](https://www.youtube.com/watch?v=yxy1BOC1-q8&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=8)
* [漸進式網頁應用程式的未來（PWA Summit 2016）](https://www.youtube.com/watch?v=kB4MgJ0AoOw&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=22)
* [邁向成功的工具（PWA Summit 2016）](https://www.youtube.com/watch?v=m2Zk5CgVX9I&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=21)
* [前往 Lighthouse 燈塔工具（PWA Summit 2016）](https://www.youtube.com/watch?v=LZjQ25NRV-E&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=19)
* [打造 60fps 的 UI 元件（PWA Summit 2016）](https://www.youtube.com/watch?v=ZqdNgn5Huqk&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=11)
* [使用 Web Components 打造 PWA（PWA Summit 2016）](https://www.youtube.com/watch?v=pBCDdeqzUlY&list=PLNYkxOF6rcIAWWNR_Q6eLPhsyx6VvYjVb&index=17)

### Chrome Dev Summit

* [與 Flipkart 大規模建構與部署 PWA（Chrome Dev Summit 2015）](https://www.youtube.com/watch?v=StdKz32M1RM)
* [使用 Polymer 打造漸進式網頁應用程式（Chrome Dev Summit 2015）](https://www.youtube.com/watch?v=g7f1Az5fxgU)
* [漸進式網頁應用程式（Chrome Dev Summit 2015）](https://www.youtube.com/watch?v=MyQ8mtR9WxI)

### 其他演講與一般概念

* [突破 1000ms 行動端顯示瓶頸（影片）](https://www.youtube.com/watch?v=Il4swGfTOSM)
* [打造漸進式網頁應用程式 - Aditya Punjani](https://www.youtube.com/watch?v=m2tvYGCdOzs)
* [專訪 Google 軟體工程師 Alex Russell - O'Reilly Fluent Conference 2016](https://www.youtube.com/watch?v=vMg9sycUnm4&list=PL055Epbe6d5bQubu5EWf_kUNA3ef_qbmL&index=36)
* [Polymer Summit 2016 YouTube 播放清單](https://www.youtube.com/watch?list=PLNYkxOF6rcICc687SxHQRuo9TVNOJelSZ&v=VBbejeKHrjg)
* [漸進式網頁應用程式與行動裝置的下一步（O'Reilly 文章）](https://www.oreilly.com/ideas/progressive-web-apps-and-whats-next-for-mobile?utm_source=twitter&utm_medium=webplatform&utm_campaign=YTknRussell-jj)
* [漸進式網頁應用程式與行動裝置的下一步（影片）](https://www.youtube.com/watch?v=JP5p6t3wNLA)
* [PWA 現在很簡單了嗎？——Thorsten Lorenz，UtahJS 2018](https://youtu.be/bKxtwzr0sy0)
* [漸進式網頁應用程式：App 的未來（PWA Taipei）](https://dev.opera.com/blog/pwa-taipei/)
* [漸進式網頁應用程式訓練營 2019 - 播放清單](https://www.youtube.com/watch?v=psB_Pjwhbxo&list=PLNYkxOF6rcIB2xHBZ7opgc2Mv009X87Hh)
* [與 Alex Russell 談漸進式網頁應用程式](https://www.youtube.com/watch?v=x7cfLDFVyHo)
* [PWA 訓練課程 2017 播放清單（Sarah Clark, Google Developers India）](https://www.youtube.com/playlist?list=PLlyCyjh2pUe9RHFCJHU0kxpaivUzADPYk)
* [執行期效能的應用科學（影片）](https://www.youtube.com/watch?v=RCFQu0hK6bU)
* [Service Worker 來了——快裝忙（影片）](https://www.youtube.com/watch?v=SmZ9XcTpMS4)
* [為何要打造漸進式網頁應用程式？ - 播放清單](https://www.youtube.com/watch?v=4UK_TDTTWnQ&list=PLNYkxOF6rcIAvsHlT44x-Kve2lG8CrDip)

## 工具

### 產生器與 CLI 工具

* [`APPLORE App Icon Generator`](https://applore.app/app-icon-generator)：免費免註冊網頁工具，可將單張 1024 px 圖片轉為包含 `favicon.ico`、Apple touch icon、192/512 px Manifest 圖示、Web Manifest 以及 iOS/Android 圖示組的 ZIP 檔。於瀏覽器快速匯出。
* [`DSW`](https://github.com/naschq/dsw)：動態產生 Service Worker、Web Manifest 及請求與轉址規則等。
* [`FaviconDL`](https://favicondl.com/tools.html)：免費網頁工具，可將圖片轉換為 favicon 與 PWA 圖示尺寸（16/32/180/192/512）及多尺寸 `.ico`，並能擷取現有網站的圖示。
* [`fetch-manifest-json`](https://github.com/hemanth/fetch-manifest-json)：從網址擷取 `manifest.json`。
* [`LogoLab`](https://logolab.fabraham.dev)：從單一 Logo 產生 PWA 圖示、可遮罩圖示對與 Manifest，並可先將點陣圖描繪成 SVG。於瀏覽器離線執行。
* [`Manifest Generator`](https://brucelawson.github.io/manifest/)：為你產生 Manifest 檔案的簡易頁面。
* [`manifest-json`](https://www.npmjs.com/package/manifest-json)：用於建立 `manifest.json` 的 CLI 工具。
* [`miTT PWA Asset Generator`](https://mittl-medien.de/pwa-asset-generator)：線上免安裝網頁工具，用於產生 PWA 圖示、iOS 啟動畫面與選配的應用程式商店圖示。
* [`Olivez Favicon & PWA Icon Generator`](https://olivez.in/tool/favicon-asset-pack-generator)：線上工具，可於本機產生 `favicon.ico`、PNG favicon、Apple touch icon、一般與可遮罩 PWA 圖示、Web Manifest、HTML 連結及可下載的素材包。
* [`PWA Asset Generator`](https://github.com/elegantapp/pwa-asset-generator)：自動化 PWA 素材產生與圖片宣告，自動生成圖示、啟動畫面、favicon 與 mstile 圖片。
* [`PWAify`](https://github.com/vladikoff/PWAify)：將 PWA 轉換為跨平台桌面應用程式的 CLI 工具。
* [`assetlinks.json Generator`](https://freehtmltoapk.com/tools/assetlinks-json-generator)：免費免註冊工具，產生 Android Trusted Web Activity（TWA）隱藏瀏覽器網址列所需的 Digital Asset Links 檔案，並正規化 SHA-256 憑證指紋。於瀏覽器執行。
* [`CodeShack Web Manifest Generator`](https://codeshack.io/web-manifest-generator/)：透過表單（名稱、配色、顯示模式、方向、起始網址、範圍）建立 `manifest.json`，並將單一 Logo 縮放為 192 與 512 px 圖示後打包下載為 ZIP。
* [`Dev Toolset Favicon Generator`](https://thedevtoolset.com/tools/favicon-generator/)：於瀏覽器免費將圖片、SVG、文字或表情符號轉換為 `favicon.ico`、深色模式 SVG favicon、apple-touch-icon、192/512 Manifest 圖示與可遮罩圖示。

### Service Worker 函式庫

* [`fetch-sync`](https://github.com/sdgluck/fetch-sync)：透過 Background Sync API 代理 Fetch 請求。
* [`msgr`](https://github.com/sdgluck/msgr)：實用的 Service Worker／用戶端訊息傳遞工具。
* [`serviceworkerware`](https://github.com/fxos-components/serviceworkerware)：在 Service Worker 之上的類 Express 中介層，便於輕鬆外掛功能。
* [`sw-delta`](https://github.com/gmetais/sw-delta)：網頁的增量快取工具。
* [`sw-precache`](https://github.com/GoogleChrome/sw-precache)：產生預快取特定資源的 Service Worker 程式碼的 Node 模組。
* [`sw-toolbox`](https://github.com/GoogleChrome/sw-toolbox)：執行期快取函式庫。
* [`UpUp`](https://github.com/TalAter/UpUp)：確保使用者無論在飛機上、電梯裡或海底兩萬哩都能隨時存取你的網站內容。
* [`verifyfetch`](https://github.com/hamzaydia/verifyfetch)：針對大型離線資源提供可續傳、具完整性驗證的下載機制。內建 Service Worker 模式，可透明驗證所有 fetch 請求。
* [`Workbox`](https://github.com/GoogleChrome/workbox)：Google 出品、用於建構漸進式網頁應用程式的 JavaScript 函式庫。

### Webpack 與框架外掛

* [`filament-pwa`](https://github.com/tomatophp/filament-pwa)：將 Laravel FilamentPHP 後台面板轉變為可安裝 PWA 的外掛，可在面板設定中管理 Manifest、圖示與 Service Worker。
* [`offline-plugin`](https://github.com/NekR/offline-plugin)：適用於 webpack（<http://webpack.github.io/>）的離線外掛（ServiceWorker、AppCache）。
* [`serviceworker-rails`](https://github.com/rossta/serviceworker-rails)：將 Service Worker 整合至 Rails Asset Pipeline 的外掛。
* [`serviceworker-webpack-plugin`](https://github.com/oliviertassinari/serviceworker-webpack-plugin)：簡化為 webpack 打包檔案建立 Service Worker 的流程。
* [`sw-precache-webpack-plugin`](https://github.com/goldhand/sw-precache-webpack-plugin)：SW Precache Webpack 外掛。

### 測試與稽核

* [`PageGuard`](https://pageguard.org)：免費網站健康掃描器，稽核效能、無障礙（WCAG 2.1）、SEO 與最佳實踐——適合在 PWA 上線前進行品質驗證。
* [`PWA Manifest Auditor`](https://github.com/edilec/pwa-manifest-auditor)：離線 Node.js CLI，根據匯出的網站清單檢查本機 Web App Manifest；缺少證據的項目會保持未完成狀態，且不執行瀏覽器或 Service Worker。
* [`Web manifest icon purpose token review`](https://kit.chcbz.net/tools/web-manifest-icon-purpose-token-review/)：貼上單一 Manifest 圖示物件，即可於瀏覽器本機預覽被辨識的 `purpose` 標記，並區分預設值與被忽略的圖示。

### 其他實用工具

* [`a2hs.js`](https://github.com/koddr/a2hs.js)：實用的現代 JavaScript 解決方案，協助使用者將 PWA 加入 iOS 行動裝置的主畫面。
* [`add-to-homescreen`](https://github.com/philfung/add-to-homescreen)：輕鬆在 iOS／Android／桌面將網站或 PWA 加入主畫面。
* [`@forlagshuset/simple-fs`](https://github.com/fagbokforlaget/simple-fs)：需要離線檔案系統嗎？SimpleFS 在 IndexedDB 之上提供簡潔的 Promise 版 Node.js 檔案 API。
* [`HNPWA`](https://github.com/tastejs/hacker-news-pwas)：以漸進式網頁應用程式實作的 Hacker News 閱讀器集合，可視為 TodoMVC 的精神繼任者。
* [`pwa-badge`](https://github.com/ali-master/pwa-badge)：為 PWA 圖示加上類似原生 App 的未讀徽章（Badging）。
* [`pure-web`](https://www.npmjs.com/package/pure-web)：強化 PWA 能力的 Web Component——提供安裝提示、離線指示器與更新通知。
* [`PWA Stack Checker`](https://pwastack.com/check)：免費的網址 PWA 檢查器，可作為 Lighthouse v12 移除 PWA 稽核後的替代工具。測試安裝條件、iPhone 主畫面、Web 推播（含 iPhone）、離線支援與應用程式商店上架準備度。免註冊。
* [`searchVIU Service Worker Test`](https://www.searchviu.com/en/service-worker-test/)：免費測試工具，找出網站的 Service Worker 註冊狀態、讀取範圍、快取與離線頁面，並顯示爬蟲在首次造訪且無 Service Worker 時看到的內容。
* [`strata-storage`](https://github.com/aoneahsan/strata-storage)：統一封裝 localStorage、sessionStorage、IndexedDB、cookies 與 Cache API 的 `get/set/remove/query/subscribe` API，支援 TTL、加密與跨分頁同步選項，並透過 Capacitor 支援 iOS 與 Android 原生儲存。
* [`PWA Guide`](https://github.com/wlkr-si/pwa)：在支援時開啟瀏覽器原生安裝提示的按鈕，附帶圖解步驟、可選選單版面，並支援 iOS 與其他瀏覽器的選配教學播放。

## 開發套件

* [`Bento starter`](https://github.com/kefranabg/bento-starter)：建構漸進式網頁應用程式的全端解決方案。
* [`Progressive Web Application skeleton`](https://github.com/PolymerLabs/progressive-webapp-config)：發行漸進式網頁應用程式的簡易骨架檔案組。
* [`pwabuilder`](http://www.pwabuilder.com/)：建構與部署漸進式網頁應用程式所需的一切工具。
* [`Web Starter Kit`](https://github.com/google/web-starter-kit)：多裝置網站開發工作流程。
* [Polymer App Toolbox](https://www.polymer-project.org/3.0/toolbox/)：「使用 Polymer 建構漸進式網頁應用程式的元件、工具與範本集合」
* [Preact CLI](https://github.com/developit/preact-cli)：「30 秒內建立你的下一個 Preact PWA」
* [Simple PWA](https://simplepwa.com)：提供建立 PWA 所需最少檔案結構的範本。
* [Stencil PWA toolkit](https://stenciljs.com/pwa/)：Ionic 推出的「輕鬆打造快速且可上線的 PWA 所需的一切工具」

## 課程

* [開發漸進式網頁應用程式課程（Developing Progressive Web Apps Course）](https://codelabs.developers.google.com/dev-pwa-training)（免費）
* [漸進式網頁應用程式入門（Getting Started with Progressive Web Apps）](https://www.pluralsight.com/courses/web-apps-progressive-getting-started)（付費）
* [漸進式網頁應用程式簡介（Intro to Progressive Web Apps）](https://udacity.com/course/intro-to-progressive-web-apps--ud811)（免費）
* [使用 JavaScript 學習打造漸進式網頁應用程式](https://www.udemy.com/course/learn-to-build-progressive-web-apps-using-javascript/)（付費）
* [漸進式網頁應用程式基礎（Progressive Web App Fundamentals）](https://www.pluralsight.com/courses/progressive-web-app-fundamentals)（付費）
* [漸進式網頁應用程式精簡大師班（The Concise PWA Masterclass）](https://www.udemy.com/course/progressive-web-apps/)（付費）
* [漸進式網頁應用程式（PWA）- 從入門到精通](https://www.udemy.com/course/progressive-web-apps-pwa-from-beginner-to-expert/)（付費）
* [漸進式網頁應用程式（PWA）- 完整指南](https://www.udemy.com/course/progressive-web-app-pwa-the-complete-guide/)（付費）

## 研討會

* [探討 PWA 的研討會清單](https://github.com/mobilehackersio/pwa-confs)

## 參與貢獻

歡迎參與貢獻！請先閱讀貢獻指南並提交 PR。
