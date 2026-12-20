---
layout: doc
lang: zh
article: true
permalink: /shogi-software-guide/
title: "將棋軟體推薦：ShogiHome、ShogiGUI、將棋所怎麼選？"
description: "下完棋想知道哪裡下錯？本文說明將棋軟體與 AI 引擎的關係，比較 ShogiHome、ShogiGUI、將棋所、ぴよ將棋等工具，教你挑一套適合自己的棋譜解析環境。"
crumb: 專欄
crumb_url: /articles/
image: "/assets/img/articles/shogihome-cover.jpg"
image_alt: "ShogiHome 同時用兩個 AI 引擎檢討局面的畫面"
image_caption: "ShogiHome 1.30.0：同一個局面同時讓兩個 AI 引擎思考，右下是評價值曲線"
image_credit: "ShogiHome（MIT License）"
image_credit_url: "https://github.com/sunfish-shogi/shogihome"
date: 2026-12-20
---

下完一盤棋，最想知道的通常是：「我到底是哪一手下壞的？」以前只能靠高手幫忙看，現在一台普通電腦裝上免費的將棋 AI，幾分鐘就能把整盤棋從頭到尾分析一遍。

這篇先說明將棋軟體的基本架構，再比較幾套台灣棋友最常用的工具，最後依照你的需求給出建議。

## 先搞懂：將棋軟體其實是兩樣東西

電腦上的將棋分析環境，通常由兩個部分組成：

- **GUI（介面軟體）**：顯示棋盤、讀取棋譜、畫出評價值（評価値）圖表。ShogiHome、ShogiGUI、將棋所都屬於這一類。
- **引擎（思考エンジン）**：真正負責「想棋」的 AI，本身沒有棋盤畫面。水匠、やねうら王都屬於這一類。

兩者之間用一套叫 **USI** 的共通規格溝通，所以大部分引擎都能裝進任何一套 GUI。可以把 GUI 想成棋盤和棋鐘，引擎則是坐在對面陪你檢討（検討）的高手：棋盤可以換，高手也可以換。

## 一張表快速比較

| 軟體 | 類型 | 平台 | 介面語言 | 適合誰 |
|---|---|---|---|---|
| ShogiHome | 電腦 GUI | Windows／Mac／Linux，另有網頁版 | 有繁體中文 | 大多數台灣棋友的首選 |
| ShogiGUI | 電腦 GUI | Windows | 日文、英文 | 想要老牌、功能扎實的解析工具 |
| 將棋所 | 電腦 GUI | Windows | 日文 | 想讓 AI 互相對戰、研究引擎的人 |
| ぴよ將棋 | 手機 App | iOS／Android | 日文 | 沒有電腦，想在手機上對局和解析 |
| 棋神アナリティクス | 雲端服務 | 瀏覽器 | 日文 | 不想自己架設、願意付費用最強 AI |

## ShogiHome：繁體中文、Mac 也能用

{% include photo.html src="/assets/img/articles/shogihome-analysis.jpg" alt="ShogiHome 的檢討畫面，棋盤上有 AI 推薦的箭頭" caption="檢討模式：棋盤上的箭頭標出 AI 的最善手（Best），下方列出候選手與評價值" credit="ShogiHome（MIT License）" credit_url="https://github.com/sunfish-shogi/shogihome" %}

ShogiHome 是開放原始碼的免費將棋軟體，前身叫「Electron 將棋」，2024 年改成現在的名字。它最大的優勢有兩個：

- **跨平台**：Windows、Mac、Linux 都能用。這類軟體過去大多只支援 Windows，用 Mac 的棋友終於有好選擇。
- **有繁體中文介面**：選單直接顯示「棋譜解析」「詰搜尋」「評價值」，對不熟日文的台灣棋友最友善。

功能方面，常用的都有：檢討、整盤棋譜解析、一次解析多盤棋的連續棋譜解析、詰（詰み）搜尋，也能讓人和 AI、AI 和 AI 對局。開發相當活躍，2024 年起加入了初學者也能對戰的內建 AI，2025 年又加入從網路直接讀取 AI 對局棋譜等功能。

{% include photo.html src="/assets/img/articles/shogihome-mobile.jpg" alt="ShogiHome 網頁版在手機與平板上的畫面" caption="網頁版：手機、平板用瀏覽器也能開，功能比電腦版少一些" credit="ShogiHome（MIT License）" credit_url="https://github.com/sunfish-shogi/shogihome" %}

**下載**：到 GitHub 的 [ShogiHome 發布頁](https://github.com/sunfish-shogi/shogihome/releases)，依作業系統下載 `-win.zip`、`-mac.zip` 或 `-linux.zip`。

## ShogiGUI：老牌的解析工具

ShogiGUI 是很多人用了多年的 Windows 解析軟體，2026 年 7 月仍有更新。它的評價值圖表清楚，能從網路讀取棋譜，也能同時用多個引擎檢討同一局面。介面可以切換成英文，網路上也找得到英文教學。

需要注意的是，新版要求 Windows 安裝 .NET Framework 4.8.1，而且只支援 Windows（官方說明裝了 Mono 的 Linux 也能執行，但比較麻煩）。

## 將棋所：歷史最久的對局 GUI

將棋所是老牌的 USI 對局軟體，主打人與 AI、AI 與 AI 的對局，內附一個簡單的範例 AI，開箱就能試玩。如果你想舉辦「AI 循環賽」、比較不同引擎的強弱，將棋所很順手；如果主要目的是檢討自己的棋譜，ShogiHome 或 ShogiGUI 會更直覺。只支援 Windows 10 以後的版本。

## 手機：ぴよ將棋

沒有電腦也沒關係。ぴよ將棋（ぴよ将棋）是日本很受歡迎的手機將棋 App，AI 從初學者到業餘七段共 40 級，對局後可以用 AI 解析，找出自己的惡手（悪手），每天還會出一題實戰詰將棋。基本功能免費，介面是日文，但操作直覺，看圖就會用。

順帶一提，第七屆龍馬盃的記譜員就是用ぴよ將棋和 Kifu for Android 記錄棋譜，存成 KIF 檔之後，任何一套 GUI 都能讀取分析。

## 不想自己架設：雲端解析服務

如果你的電腦效能普通，又想用最強的 AI，可以考慮雲端服務。日本的 HEROZ 推出「棋神アナリティクス」，在瀏覽器上同時用 dlshogi 和水匠解析，不需要自己準備高階電腦。缺點是解析功能要付費，推出時的方案是每月 11,000 日圓、可用 10 小時，適合研究需求很高的棋友，一般練習不太需要。

## AI 引擎要裝哪一個？

GUI 選好之後，還要裝一個引擎：

- **水匠＋やねうら王**：最常見的組合。水匠負責判斷形勢，やねうら王負責往下讀棋。這個組合在 2026 年 11 月的第 7 回世界將棋 AI 電竜戰再次奪冠，一般電腦就能跑得很好。
- **つようら王 11 mini**：2026 年 10 月免費公開的輕量版，檔案大小不到水匠 5 的七分之一，棋力卻更強，適合筆電或比較舊的電腦。
- **dlshogi**：深度學習型的 AI，需要高階顯示卡（GPU）才能發揮實力，一般棋友不必優先考慮。

やねうら王的主程式可以在 [GitHub](https://github.com/yaneurao/YaneuraOu/releases) 下載，水匠等評價檔則從各開發者公開的頁面取得，下載後在 GUI 的「引擎設定」裡登錄即可。

## 怎麼選？

- **第一次接觸、想要中文介面** → ShogiHome＋水匠
- **用 Mac** → ShogiHome（幾乎是唯一的好選擇）
- **只有手機** → ぴよ將棋，或 ShogiHome 網頁版
- **電腦比較舊** → ShogiHome＋つようら王 11 mini
- **想讓 AI 互相對戰** → 將棋所

## 用 AI 檢討的三個提醒

1. **對局中絕對不能用。** AI 只用在賽後檢討。正在下的棋（包含線上對局）開 AI 輔助，就是作弊。
2. **先自己想，再看 AI。** 先用自己的話整理「我覺得哪裡下壞了」，再拿去和 AI 對照，進步會比直接看答案快很多。
3. **看轉折，不看數字。** 評價值從 +200 掉到 −800 的那一手，才是最值得研究的地方；不必糾結每一手差幾十分。

## 下一步

還不太會看棋譜？先讀[第 7 課：看懂棋譜](/learn/07-notation/)。想找人下棋累積棋譜，可以參考[線上下將棋推薦](/play-shogi-online/)，或[加入 LINE 社群](/#community)參加例會。也可以到[棋譜庫](/games/)，拿第七屆龍馬盃的實戰棋譜，用今天介紹的軟體檢討看看。
