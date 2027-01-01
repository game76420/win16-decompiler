# Win16 Decompiler — 16 位元 Windows / DOS 反編譯器

單一 Python 檔案、免安裝的 16-bit 反編譯器：把 Windows 3.x NE 與 DOS MZ/COM 程式還原成可讀的偽 C。介面預設繁體中文，可切換 English。

> 狀態：第二十八輪（2027-01-01），71,914 行，513 項測試全過。

![繁中 GUI](screenshots/gui_zh.png)

## 定位

Hex-Rays 明文不支援 16-bit 函式偽 C；IDA 能載入 NE 反組譯，但沒有 16-bit 偽 C。本工具補這個缺口：NE/MZ 解析、Win16 ordinal 命名、far call 與 Pascal 呼叫慣例、資源、Big5 字串、Win16 struct 預設、16-bit 偽 C。不宣稱取代 IDA/Ghidra，與它們互補（可匯入 IDA Functions TSV 命名）。

主要用途：老遊戲/老軟體重製前的規則查證（常數、跳轉表、AI 分派、地圖/存檔格式、資源與字串）。

## 功能

- 格式：Win3.1 NE exe/dll（完整）、DOS MZ、.COM、SYS/DRV、overlay 報告；LE/LX 實驗級
- 自動靜態脫殼：LZEXE、PKLITE（含 NE 與變體）、DIET、EXEPACK、UPX（DOS）、LZX（自產真格式 27/27 逐位元驗證，歷史流通樣本未驗證）——只靜態解壓，絕不執行樣本
- 反組譯、CFG Graph（分層佈局/小地圖/節點分組摺疊）、Proximity 鄰近圖、偽 C、Hex 修補
- switch 三型態還原（jump table / cmp chain / sub chain）、WM_ 訊息標籤
- CRT 簽名（自有表，命中皆標推定）、Win16 API 原型 600 支、型別傳播
- Structures/Enums（T/M 套用）、U/D/C/A 增量重分析、專案存檔、Undo/Redo
- Big5/GB 字串、資源提取、xrefs、IDA 對齊快捷鍵、中英介面（預設繁中）
- GUI + CLI 匯出，單檔 Python 3，零第三方相依

![Graph](screenshots/graph.png)
![偽 C](screenshots/pseudocode.png)

## 成熟度矩陣

| 類別 | 成熟度 |
|---|---|
| NE Win16 | 完整 |
| MZ / COM / 七種脫殼（含 LZX）/ SYS-DRV / QuickBasic 命名 / overlay | 可用 |
| LE/LX（DOS extender） | 實驗+（偽 C 結構化較弱） |
| Clipper / FoxPro 語意偽碼 | 可用（原型，B 級推定明標） |
| VB4-16 識別/表單名/程序邊界 | 可用；descriptor 表/偽 Basic 實驗；事件僅偵測、opcode 未支援 |
| QuickBasic 偽 BASIC | 實驗（clean 99.78%，可重編譯 0/4 未驗證） |
| Turbo Pascal 識別 | 可用；pseudo-Pascal 實驗 |
| Delphi DFM（文字/1995 真 .DFM） | 可用；Delphi 1 NE 內嵌未驗證 |
| PE（Win32/64） | 明確拒絕，請用 Ghidra/IDA |
| Turbo Pascal 專屬、LIF/PAK 壓縮、Borland near malloc/scanf 簽名 | 未支援/無樣本 |

「所有 16-bit 都能解」未達成；上表逐類誠實標示。

## 與 Ghidra 同樣本對照（30 檔，29 成功/PE 拒絕）

![量化表](screenshots/benchmark_table.png)

| 指標 | 本工具（第二十八輪） | Ghidra 12.2 |
|---|---:|---:|
| 覆蓋率 | **95.34%** | 75.96% |
| goto 殘留 | 1,636（數字較低，但整體主要靠 flag 物化、非真結構化；第二十六至二十八輪增量為真結構化） | 2,641 |
| 函式 | 7,182 | 6,020（我們含替代入口/碎片殘留，邊界仍輸） |
| switch | 221（jump_table 約 165 ≈ Ghidra，地板 189 證明、餘為推定鏈口徑） | 162 |
| 打包檔（PRE2） | 脫殼後 439 函式 | 1 函式 |
| Big5 繁中字串（WINMINE_TC） | 24 | 0 |
| CRT 簽名命名 | 266 | 0 |

誠實結論：**goto 數字已低於 Ghidra，但整體主要靠 flag 物化，不宣稱結構化超越；真結構化、型別成熟度（arg 37.7%）、函式邊界、switch 口徑仍 Ghidra 勝。16-bit 專門化（覆蓋、脫殼、Big5、CRT、Win16 語意、單檔免安裝繁中）本工具勝。** CPU 全量量測受共享機負載污染，不下速度結論。

## 安裝與使用

需求：Python 3（GUI 需 tkinter）。免安裝、無第三方套件。

```bash
# GUI（預設繁體中文）
python3 win16_decompiler.py
python3 win16_decompiler.py game.exe --gui
python3 win16_decompiler.py --lang en        # English UI

# CLI 匯出完整報告
python3 win16_decompiler.py game.exe --export out/
python3 win16_decompiler.py game.exe --ne    # 只看結構
python3 win16_decompiler.py game.exe --export out/ --ida-funcs funcs.tsv
python3 win16_decompiler.py packed.exe --unpack-out unpacked.exe
python3 win16_decompiler.py packed.exe --no-unpack
```

匯出檔案：`summary.txt`（總覽/覆蓋/脫殼狀態）、`all_procs.c`（全部偽 C）、`procedures.txt`、`functions.txt`（IDA TSV 相容）、`strings.txt`、`imports_used.txt`、`ne.txt`、`types.txt`、`index.txt`，及資源目錄。

## 給 AI 的使用說明

把 DOS/Win3.1 老遊戲交給 AI 重製時，建議流程：

1. `python3 win16_decompiler.py GAME.EXE --export out/`（打包檔會自動靜態脫殼）
2. 先讀 `out/summary.txt` 確認格式、覆蓋率、脫殼狀態與未解標記
3. 用 `out/strings.txt` 找文字/格式線索，`out/functions.txt` 找入口與命名
4. 在 `out/all_procs.c` 查規則：常數、跳轉表、switch 分派、載入/存檔格式
5. 偽 C 是推測不是原始碼：標「推定」處不可當證據；規則須以實際遊玩/原版畫面驗證後才實作
6. PE 遊戲（Win95 後）本工具拒絕，改用 Ghidra/IDA；VB 程式改用 VB 解碼器

## 邊界與聲明

- 只做靜態分析，絕不執行樣本；脫殼為靜態解壓。
- 推定一律明標（CRT 身分、型別、編碼、min/maxalloc 等），不宣稱證實。
- Windows 真機 GUI 尚未完整驗證（開發環境為 Linux/Xvfb 截圖）。
- 本工具供保存、研究與互通性用途；反編譯他人軟體的散布與再利用請自行確認授權，勿把原版程式/素材打包散布。

## License

MIT（見 LICENSE）。

---

# English

A single-file, zero-dependency Python decompiler for 16-bit Windows NE and DOS MZ/COM programs, producing readable pseudo-C. UI defaults to Traditional Chinese, switchable to English.

Hex-Rays explicitly does not support 16-bit pseudo-C; this tool fills that gap (NE/MZ parsing, Win16 ordinal naming, far calls/Pascal convention, resources, Big5 strings, Win16 struct presets) and complements IDA/Ghidra rather than replacing them.

Highlights: static unpacking (LZEXE/PKLITE/DIET/EXEPACK/UPX, never executes samples), CFG graph with minimap and node grouping, proximity browser, three switch forms with WM_ labels, CRT signatures (marked as inference), 600 Win16 API prototypes with type propagation, Structures/Enums, U/D/C/A incremental reanalysis, project save/load, IDA-aligned shortcuts, GUI + CLI export.

Measured on the same 30-file set vs Ghidra 12.2 (round 28, 71,914 lines, 513 tests): coverage 95.34% vs 75.96% (ours), residual goto 1,636 vs 2,641 (numerically lower, but overall still mainly flag materialization, not true structuring — no claim of surpassing Ghidra; rounds 26-28 increments were true structuring), switch 221 vs 162, CPU timing polluted by shared-machine load (no speed conclusion), packed PRE2 439 vs 1 functions, Big5 strings 24 vs 0, CRT naming 266 vs 0. Honest summary: Ghidra wins true structuring/types/boundaries; this tool wins 16-bit specialization. PE is explicitly rejected; LE/LX is experimental; VB4 events are detection-only and its opcodes unsupported; LZX unpacking verified on self-produced genuine-format samples (27/27), historical samples unverified; Windows real-machine GUI untested.

```bash
python3 win16_decompiler.py                 # GUI
python3 win16_decompiler.py game.exe --export out/
python3 win16_decompiler.py --lang en
```

MIT licensed. Static analysis only; inferences are labeled; verify recovered rules against the original program before relying on them.
