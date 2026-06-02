# maplerstar — 與 Cursor 對話說明

這個資料夾主要用來放「怎麼跟 AI 聊楓谷復刻服」的說明。遊戲設定本身在 Cursor **Skill** 裡，不在這個 repo 的程式碼中。

---

## Skill 放在哪裡？

| 類型 | 路徑 | 說明 |
|------|------|------|
| 個人 Skill（可選） | `~/.cursor/skills/maplestar-profile/SKILL.md` | 所有專案都能用；適合跨專案共用 |
| **專案 Skill（目前使用）** | `本資料夾\.cursor\skills\maplestar-profile\SKILL.md` | 最容易在專案中看到，也能跟 git 一起備份 |

`.cursor` 在使用者目錄下可能是**隱藏資料夾**。在檔案總管請開啟「顯示隱藏的項目」，或直接在 Cursor 用 **檔案 → 開啟檔案** 貼上完整路徑。

**Skill 名稱：** `maplestar-profile`

---

## 怎麼提問比較好？

### 可以直接問（建議）

不必每次貼一大段設定。只要問題和楓谷、裝備、卷軸、潛能、楓幣有關，AI 會依 Skill 裡的設定回答。

**範例：**

- 「路上有人賣 76 攻 7 卷聖龍槍 5m，值得買嗎？」
- 「只有 1m，要先存錢還是賭一顆可疑方塊？」
- 「這把槍還能點幾卷？用 60% 還是 100% 比較划算？」

### 想更保險時

開頭加一句即可：

- 「依我的楓谷復刻服設定回答」
- 「用 maplestar skill 幫我看」

### 貼上時請盡量包含

AI 沒看到你的遊戲畫面，**數字越完整，建議越準**：

- 裝備名稱、等級、白字攻擊、已點卷數、卷軸成功率痕跡（若有）
- 潛能主／附加各幾條、是否已開附加
- 賣家喊價、你手上楓幣（若和 Skill 裡不同要說）
- 你的目標（例如：先衝面板、先保命不爆、純刷錢階段）

**範例（好的問法）：**

> 我現在大約 3m。自由市場有人賣「特殊 76 攻、已 7 卷、主潛 12% 物攻、附加未開」聖龍槍 8m。我剛四轉機甲，要買嗎？

---

## 設定變了怎麼辦？

在對話裡說即可，例如：

- 「更新設定：現在楓幣約 5m，已不在百草谷刷錢」
- 「更新設定：聖龍槍改成 82 攻、還能點 3 卷」

請 AI **順便改 Skill 檔**（`SKILL.md`），下次就不用重講。

你也可以自己編輯：

`~/.cursor/skills/maplestar-profile/SKILL.md`（個人）

或編輯專案版：

`.cursor/skills/maplestar-profile/SKILL.md`

### 本機快速查實際完整路徑（PowerShell）

```powershell
Join-Path $env:USERPROFILE ".cursor\skills\maplestar-profile\SKILL.md"
Resolve-Path ".\.cursor\skills\maplestar-profile\SKILL.md"
```

常改區塊：第 5 點財政、市價表、目前武器面板摘要。

---

## Skill 裡目前記住的設定（摘要）

詳細內容以 `SKILL.md` 為準，這裡只作快速對照：

- 職業：機甲戰神（剛四轉；+1 全技能帽、+6 物攻引擎、副武潛能物攻 +12）
- 武器：120 等聖龍槍，乾淨白字 **78 攻**
- 卷軸：無 30%；10% +5 攻、60% +2 攻、100% +1 攻
- **主潛／附加潛能與上卷都可能直接爆裝**
- 參考市價：可疑方塊 0.4m、潛能賦予卷 70% 8.7m、裝飾品印章 50% 3.8m、76 攻 7 卷 3 排胚 6.6m
- 財政：極貧（約 1m），百草谷刷稻草人印鈔

---

## 這個 repo 和 Cursor 的關係

- **README.md**（本檔）：給「人」看的操作說明。
- **Skill**：給「AI」看的遊戲規則與你的角色設定。
- 開啟 Cursor 時可以 **File → Open Folder** 選 `maplerstar`，專門用來問楓谷問題。
- 建議優先維護專案 Skill；若你日後在很多不同資料夾都要問同一套設定，再同步一份到個人 Skill。

---

## 常見問題

**Q：為什麼我有時在 `maplerstar` 看得到 Skill，有時看不到？**  
A：如果你用的是專案 Skill，路徑在 `.cursor/skills/maplestar-profile/SKILL.md`；如果是個人 Skill，則在 `~/.cursor/skills/`。

**Q：每次都要 @skill 嗎？**  
A：通常不用。問題提到楓谷、裝備、潛能等就會觸發；不確定時加一句「依復刻服設定」。

**Q：和 Gemini 那段 prompt 的差別？**  
A：Gemini 要每次貼；Cursor 把設定放在 Skill，對話只問「今天的事」即可。

---

*最後更新：2026-06-02（建立 Skill 與本說明時）*
