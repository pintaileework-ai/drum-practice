# Drum Practice — 打鼓練習記錄

Pintai 的打鼓練習工具：節拍器 + 練習記錄整合在一起。
老師要求記錄每個練習能打到的速度（BPM），才知道速度推到什麼程度。

An integrated drum practice tool for Pintai: metronome + practice log in one place.
His teacher wants the tempo (BPM) of each exercise logged, to see how far the speed has been pushed.

## 練習清單 Exercises

### 雙手 Hands
1. Single strokes — `RLRL RLRL`
2. Double stroke — `RRLL RRLL`
3. Paradiddle — `RLRR LRLL RLRR LRLL`

### 加腳 With kick (K = kick drum)
1. `RK RK RK`
2. `RLK RLK RL`
3. `RLKK RLKK RLK`

## 設計 Design

- **整合，不分開** — 練習時開著節拍器推速度，推到乾淨的速度順手一按就記錄，記錄的速度就是節拍器當下的速度，不會記錯，也不會因為要切換工具而懶得記。
- 點進一個練習，節拍器自動開在上次記錄的速度；大顆 +/- 按鈕往上推。
- 節拍器：細分選擇（四分音符 / 八分 / 十六分）、第一拍重音、燈號顯示（靜音也能練）、tap tempo。
- 記錄：一按記錄當下 BPM，可標「乾淨」或「勉強」。
- 進度：每個練習有進度圖（速度隨時間往上爬）；另有一頁老師總覽，六個練習目前推到多少一目了然。
- 手機優先，大按鈕，拿著鼓棒也能操作。

## 狀態 Status

- 2026-12-15：專案開始，工具同日完成。工具本身在 Muse 裡以 Space 形式存在（`drum-practice`），這個 repo 存專案文件、練習清單與參考資料。
- 製作時參考了網上 rudiment 練習資料與 GitHub 上類似的開源專案（節拍器 / 練習記錄工具），只作設計參考，不抄 code。參考清單見 `references.md`。
- 功能：六個練習（雙手 / 加腳）、節拍器從上次速度開始、±1/±5、滑桿、tap tempo、四分/八分/十六分細分、第一拍重音 + 拍點燈、一按記錄「乾淨 / 勉強」、每個練習的進步圖、補記與刪除、「給老師看」總覽（最佳乾淨速度、從多少推到多少、近 30 天進步）。紀錄存在伺服器端，從空白開始。
