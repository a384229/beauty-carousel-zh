# 美業輪播貼文 skill（beauty-carousel-zh）

給美容工作室用的 IG／FB 輪播貼文 skill：皮膚保養、美甲、霧眉的題目庫、有流量的 9 種輪播格式、口語貼文說明文字公式，以及 18 張 1080×1350 模板（B01 柔霧奶茶、B02 瑞士極簡）。

## 只想用模板
下載 `assets/templates.html`，用 Chrome 打開：點文字直接改、點照片框換照片、按「下載 PNG」。需要連網（載入字型）。

## 安裝成 Claude skill
1. 下載 [`beauty-carousel-zh.zip`](dist/beauty-carousel-zh.zip)（點進去後按右上角的下載鍵）。
2. **claude.ai 網頁／桌面版**：先到「設定 → 功能」打開「程式執行與檔案建立」，再到「自訂 → Skills → ＋ → 上傳」，選這個 zip。
3. **Claude Code**：把 zip 解開，資料夾放到 `~/.claude/skills/beauty-carousel-zh/`。
4. 之後跟 Claude 說「幫我做一篇霧眉輪播」「美甲貼文」「保養輪播」就會用到。

## 裡面有什麼
| 檔案 | 內容 |
|---|---|
| SKILL.md | 流程、風格、模板編號與字數上限 |
| references/formats.md | 9 種有流量的輪播格式與頁序 |
| references/topics.md | 保養、美甲、霧眉各 10 個題目 |
| references/captions.md | 貼文說明文字 6 段公式與範例 |
| references/compliance.md | 法規用語自查 |
| assets/templates.html | 18 張可編輯模板 |

字型用 Google Fonts（Noto Sans TC、Noto Serif TC、Cormorant Garamond、Inter），皆為 SIL Open Font License。
