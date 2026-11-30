# NOTES — 目前進度白板

> 每次工作結束時更新。只寫「現在的狀態」；歷史決定寫在 `log.md`。

更新：2026-11-30

## 已上架

- CP-01 potential-outcomes ✅
- CP-02 confounding-dag ✅
- CP-03 immortal-time-bias ✅（2026-11-30 摘要頁的下一份改指向 CP-04、CP-05，待 push）

## 已完成、待 push

- CP-04 selection-bias（進階，12 分鐘）：本機 `check.py` 通過，已在瀏覽器翻過每一頁；尚未 push。
- CP-05 target-trial（實務，12 分鐘）：同上；尚未 push。
- push 前照 `AGENTS.md` §9 再檢查一次，並取得使用者同意（§8）。

## 候選題目（還沒寫文字稿）

- CP-06 `propensity-score`：傾向分數是在做什麼——接 CP-02 的干擾調整與 CP-04 的加權
- CP-07 `negative-control`：陰性對照——怎麼知道還有沒量到的偏誤
- CP-08 `active-comparator`：活性對照與新使用者設計——接 CP-05 的時間零點

## 已知待改

- CP-02 的互動頁在 `.two-col` 上寫了行內 `grid-template-columns`，可能蓋掉手機版的單欄規則（只看到程式碼，還沒在 375px 實測；CP-05 已避開這個寫法）。
- 手機寬度下，DAG 與時間軸的 SVG 文字偏小（CP-02、CP-04 都有）。
