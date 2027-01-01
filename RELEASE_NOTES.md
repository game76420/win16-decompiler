# Release Notes

## v28（第二十八輪，2027-01-01）
- 主程式 71,914 行，513 項測試全過，稽核唯一 callee／字串真遺失 0
- goto 1,636（30 檔同口徑，數字低於 Ghidra 2,641，但整體主要靠 flag 物化，不宣稱結構化超越；第二十六至二十八輪增量為真結構化）
- 覆蓋 95.34%（Ghidra 75.96%）、函式 7,182、switch 221（地板 189 證明）、arg 型別 37.7%
- CPU 全量量測受共享機負載污染，不下退步／進步結論
- 不能解項：VB4 事件僅偵測、opcode 未支援；DFM NE 實驗；LE type6 實驗（真樣本 0）；PE 維持拒絕
- 五項程度：VB4 識別/表單/邊界可用、descriptor/偽 Basic 實驗；Clipper/FoxPro 語意偽碼原型可用；QB 偽 BASIC 實驗（FreeBASIC 編譯連結 4/4、BC.EXE 未驗證）；TP pseudo-Pascal 實驗；DFM 可用、NE 內嵌實驗

## v25（第二十五輪，2027-01-01）
- 主程式 62,017 行，489 項測試全過，稽核唯一 callee／字串真遺失 0
- goto 1,848（30 檔同口徑，數字低於 Ghidra 2,641，但收益約 87% 為 flag 物化，不宣稱結構化超越）
- 覆蓋 95.34%（Ghidra 75.96%）、函式 7,182、switch 293、flag 佔位 15,303
- 完全不能解項：VB4 descriptor 表實驗（1448/1498）、LZX 解包可用（自產真格式 27/27，歷史樣本未驗證）、DFM 1995 真檔可用（6/6）、QuickBasic 可重編譯仍 0/4 未驗證、PE 維持拒絕
- 五項程度：VB4 識別/表單/邊界可用、事件僅偵測、opcode 未支援；Clipper/FoxPro 語意偽碼原型可用；QB 偽 BASIC 實驗；TP pseudo-Pascal 實驗；DFM 可用、NE 內嵌未驗證

## v19（第十九輪，2026-12-31）
- goto 16,005 → 14,031（與 Ghidra 2,641 差距 5.3 倍）
- 覆蓋 95.34%、函式 7,215、switch 324、290 項測試全過

## 已知限制
- Windows 真機 GUI 未完整驗證；PE 拒絕；LE/LX 實驗級
- 推定明標，偽 C 非原始碼
