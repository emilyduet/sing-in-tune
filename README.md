# 唱準一點｜吉他調音器，加上一個「你唱多高、飛機就飛多高」的練唱遊戲

> A guitar / ukulele tuner and a pitch-training game in one page: sing and a paper plane flies at your pitch through rings on a 3D staff. Hand-written pitch detector (MPM candidates + harmonic model), auto transpose to your range, latency alignment, 7 public-domain songs. Audio never leaves the device. Made by Claude Opus 5.6.

打開麥克風就能替吉他、烏克麗麗調音：紙飛機飛太低就把弦轉緊，飛太高就放鬆。另外有 7 首老歌的練唱遊戲，會先量你的音域，再把整首歌移到你唱得到的高度，最後畫出你哪個音偏高、哪個音偏低。聲音只在你的手機裡算，不錄音、不上傳。

**直接用（手機、電腦都可以，不用下載、不用註冊）：https://emilyduet.github.io/sing-in-tune/**

影片：https://youtu.be/XZIBZ5XKjBg

![偏低 38 音分：把弦轉緊一點](media/tuner.jpg)

## 怎麼用

1. 按「打開麥克風，開始調音」，瀏覽器問要不要用麥克風時，選允許。
2. 撥一條弦，看飛機：偏低就把弦轉緊，偏高就放鬆，飛進中間的圈就準了。按弦的名字可以先聽標準音。
3. 到「紙飛機」選一首歌，先唱三秒「啊」量音域，再跟著圈圈唱。怕旋律不熟，先按「先聽一遍」。
4. 唱完看成績單：藍色是正確的音，紅線是你唱的。聲音晚到（藍牙耳機很常見）會自動對齊再打分數。
5. 在外面不方便唱，可以按「用手指試玩」。

| 唱多高，飛多高 | 手機直式 |
|---|---|
| ![唱多高，飛多高](media/sing.jpg) | ![手機直式](media/phone.jpg) |

## 我們的實測

- Claude Opus 5.6 做這一個花了 61 分 02 秒，輸出 178,336 個 token，網頁程式 574 行。
- 6,000 段合成聲音（吉他、烏克麗麗、男聲、女聲、哨音，加四種大小的雜音）：抓錯音 0 段，沒聽到 0 段，調音用的長度最多差 2.4 音分。
- 安靜、白雜音、低頻雜音各 200 段：亂報 0 次。
- 假麥克風播六條故意調歪的弦（低 20、高 15、低 5、高 30、剛好、低 40 音分）：畫面六條都讀對。
- 讓電腦唱《小星星》：唱準 100 分，整首高 40 音分 75 分，高 60 音分 57 分，高 100 音分（半音）20 分，不出聲 0 分。
- 還沒測過：真的手機、真的吉他、真人唱歌。一次只能聽一個音，刷和弦不行。
- 用電腦模擬的手機觸控（390x844）和滑鼠（1280x720）玩過，沒有在每一種實體手機上測過，有問題歡迎開 issue。

## 踩到的坑

- **聲音晚 0.2 秒，唱準也只有 64 分**：手機和藍牙耳機的聲音會晚到。成績單改成先找出整首晚了多少，對齊再打分數，同樣的歌聲變成 100 分；唱歪的人不會因此加分。
- **完全沒唱，也「穿過 6 圈」**：飛機剛好滑過圈圈。改成有出聲才算。
- **高音被報成低八度**：候選太多時，把最短的週期丟掉了。改成一定留著。

## 自己改

1. 按右上角 Code → Download ZIP，解壓縮。
2. 在資料夾裡開一個本機網站（直接點兩下 index.html 不行，瀏覽器會擋）：有 Python 就執行 `python -m http.server 8000`，再打開 http://localhost:8000 。
3. 把 `prompt.txt` 和 `KIT.md` 貼給 Claude Code，說你想改什麼。

網址加 `?demo=1` 會自動示範，加 `?perf=1` 會顯示 fps 和物理花的時間。

## 裡面有什麼

- `index.html`：整個網頁
- `vendor/kit.js`：我們寫的小工具，把畫面、物理、聲音接起來（用法看 `KIT.md`）
- `prompt.txt`：給 Claude 的題目原文
- `design-notes.md`：Claude 做完自己寫的筆記
- `vendor/rapier`、`vendor/tone`、`vendor/three`：原專案的檔案和授權

## 授權

我們寫的部分採 [CC BY-NC 4.0](LICENSE)：歡迎玩、改、分享，請標示 EmilyDuet 並附上這個專案的連結，不可以商業使用。

[Rapier](https://github.com/dimforge/rapier.js)（Apache-2.0）、[Tone.js](https://github.com/Tonejs/Tone.js)（MIT）、[three.js](https://github.com/mrdoob/three.js)（MIT）照原專案的授權。這是個人研究作品，跟這三個專案沒有合作關係。

製作：[EmilyDuet](https://www.youtube.com/channel/UC3T-DiCgDp4_JdcTGE6ZIFQ)
