# ⚙️ SETUP.md — TeachMart AI 部門 Skill Pack 安裝指南

> 本文件說明如何安裝 TeachMart AI 部門的 9 個角色 Skill，以及如何串接 Gmail、Google Drive、Canva 三個 MCP 工具，解鎖完整的自動化工作流程。

---

## 📋 安裝前確認

在開始之前，請確認你有：

- [ ] Claude.ai 帳號（Pro 方案建議，功能最完整）
- [ ] 下載了以下 9 個 Skill 檔案：
  - `01-brief-analyst.md`
  - `02-ai-researcher.md`
  - `03-content-planner.md`
  - `04-script-writer.md`
  - `05-video-director.md`
  - `06-brand-design.md`
  - `07-marketing-materials.md`
  - `08-social-media.md`
  - `09-project-manager.md`
- [ ] （可選）準備好 Gmail、Google Drive、Canva 的帳號，用於 MCP 串接

---

## 🚀 Step 1：建立 Claude 專案

1. 前往 [claude.ai](https://claude.ai)
2. 左側側欄點選 **Projects（專案）**
3. 點選 **New Project（建立新專案）**
4. 命名為：`TeachMart AI 部門`

---

## 📤 Step 2：上傳 Skill 檔案

1. 進入剛建立的專案
2. 點選 **Project Instructions（專案指令）**
3. 將 9 個 Skill 檔案的內容依序貼入（建議一個角色一個區塊，方便日後單獨更新）
4. 儲存

### 驗證安裝

在專案內開啟新對話，輸入：

```
我收到一個業配邀請，幫我分析一下
```

✅ 預期：brief-analyst 角色啟動，詢問任務細節並開始解析

---

## 🔌 Step 3：MCP 串接

MCP 讓 Claude 直接操作外部工具，省去手動複製貼上的步驟。以下三個 MCP 對應 TeachMart 部門的核心工作流程。

---

### 3-1 Gmail MCP

**使用職位**：`brief-analyst`、`project-manager`

**功能說明**：
- brief-analyst 直接讀取 Gmail 中的業配合作信、創作者招募邀請、平台合作洽談信件，不需要手動貼內容
- project-manager 確認信件中的時程、截止日、交付項目，直接轉為任務清單

**串接步驟**：
1. 前往 Claude.ai **Settings（設定）→ Integrations（整合）**
2. 找到 **Gmail** 並點選「Connect」
3. 使用你的 Google 帳號授權（建議使用 TeachMart 業務用信箱）
4. 授權完成後，在對話中說「幫我讀一下最近的合作信件」即可使用

**使用範例**：
```
幫我看一下 Gmail 裡最近一週有沒有業配邀請或創作者合作信，整理成 brief 格式
```
```
幫我找一下跟 OO 品牌的信件往來，整理出對方的需求和截止日
```

---

### 3-2 Google Drive MCP

**使用職位**：`brief-analyst`、`content-planner`、`script-writer`、`video-director`、`project-manager`

**功能說明**：
- 所有職位的輸出文件（腳本、企劃書、分鏡表、交付清單）可直接存進指定的 Google Drive 資料夾
- brief-analyst 可讀取 Drive 中的舊 Brief 或參考資料
- project-manager 可讀取和更新進度追蹤表

**建議 Drive 資料夾結構**：
```
TeachMart AI 部門/
├── 00_Brief 解析/
│   ├── [YYYY-MM] 案件名稱_brief.md
├── 01_內容企劃/
│   ├── 考試行事曆.md
│   └── [YYYY-MM] 案件名稱_企劃.md
├── 02_腳本文案/
│   └── [YYYY-MM] 案件名稱_腳本.md
├── 03_分鏡拍攝/
│   └── [YYYY-MM] 案件名稱_分鏡表.md
├── 04_素材輸出/
│   ├── IG 貼文/
│   ├── 海報 Banner/
│   └── 社群排程/
└── 05_進度追蹤/
    └── 本季進度表.md
```

**串接步驟**：
1. 前往 Claude.ai **Settings → Integrations**
2. 找到 **Google Drive** 並點選「Connect」
3. 使用你的 Google 帳號授權
4. 建議只開放「TeachMart AI 部門」資料夾的存取權限，不需要授權整個 Drive

**使用範例**：
```
把這份腳本存到 Google Drive 的「02_腳本文案」資料夾，檔名格式：2026-06_學測攻略_腳本
```
```
幫我讀一下 Drive 裡的「考試行事曆」，確認下個月有哪些考試節點需要準備素材
```

---

### 3-3 Canva MCP

**使用職位**：`marketing-materials`、`brand-design`

**功能說明**：
- marketing-materials 直接在 Canva 生成海報、IG 貼文、Banner，無需描述後再手動製作
- brand-design 在 Canva 讀取和更新品牌設計系統（Brand Kit），確保新素材套用 TeachMart 品牌色

**串接前建議先完成**：
在 Canva 帳號內設定好 TeachMart Brand Kit：
- [ ] 上傳 TeachMart Logo（主色版 + 白色版 + 黑色版）
- [ ] 設定品牌主色（Primary + Secondary）
- [ ] 設定品牌字型（思源黑體 / Noto Sans TC）

**串接步驟**：
1. 前往 Claude.ai **Settings → Integrations**
2. 找到 **Canva** 並點選「Connect」
3. 使用你的 Canva 帳號授權
4. 授權完成後，Claude 可直接在你的 Canva 帳號內建立和編輯設計稿

**使用範例**：
```
幫我做一張 IG 方形貼文（1080×1080），主題是「學測 30 天倒數」，套用 TeachMart 品牌色，風格乾淨有活力
```
```
幫我做學測季的 Stories 素材系列：D-30 / D-14 / D-7 / D-1 各一張，尺寸 1080×1920
```
```
幫我讀一下 Canva 裡現有的 TeachMart Brand Kit，整理出目前的色彩和字型規範
```

---

## ✅ Step 4：完整功能驗證

安裝並串接完成後，用以下指令測試各功能：

### 基本角色切換測試
```
我想做一支學測衝刺的短影片，受眾是高三生，預計下個月上線，幫我規劃一下
```
> ✅ 預期：brief-analyst 解析需求 → 建議啟動 content-planner 規劃方向

### Gmail MCP 測試
```
幫我看一下 Gmail 裡最近有沒有業配或合作信件需要回應
```
> ✅ 預期：brief-analyst 呼叫 Gmail，讀取信件並整理成 brief 格式

### Google Drive MCP 測試
```
幫我把剛才的企劃存到 Google Drive 的企劃資料夾
```
> ✅ 預期：文件直接寫入 Drive，回覆存檔連結

### Canva MCP 測試
```
幫我在 Canva 做一張創作者招募的 IG 貼文，強調 80% 分潤
```
> ✅ 預期：marketing-materials 啟動，直接在 Canva 生成設計稿

---

## 🔧 常見問題

**Q：MCP 沒有反應，Claude 沒有讀取 Gmail / Drive / Canva？**

A：確認你是在 Claude.ai 的**專案（Project）**內對話，不是在一般對話視窗。串接的 MCP 只在有授權的帳號下生效。

---

**Q：Canva 生成的設計稿套用了品牌色嗎？**

A：需要先在 Canva 完成 Brand Kit 設定（Logo + 色彩 + 字型），串接後 Claude 才能套用。如果沒有設定，Claude 會輸出設計規格說明，你再手動在 Canva 製作。

---

**Q：沒有 MCP 串接還能用嗎？**

A：完全可以。所有 Skill 在純文字模式下都能完整運作：
- 沒有 Gmail MCP → 把信件內容手動貼給 brief-analyst
- 沒有 Drive MCP → 把輸出內容手動複製到 Drive
- 沒有 Canva MCP → marketing-materials 輸出設計規格書，你再手動在 Canva 製作

---

**Q：可以只串接部分 MCP 嗎？**

A：可以，三個 MCP 各自獨立，按需求串接即可。建議優先串接 Canva，設計工作量最大，效益最明顯。

---

**Q：如何更新 Skill 內容？**

A：在 Claude.ai 專案的 Project Instructions 中，直接替換對應的 Skill 內容即可。其他 Skill 不受影響。
