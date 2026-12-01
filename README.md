# Seraphina Nightshade｜瑟拉菲娜

台灣個人勢 VTuber 的介紹、角色設定與直播／社群入口。

## 本次更新

- 新增完整角色設定圖，保留原始比例與內容。
- 圖片可顯示全圖、放大查看細節、另開原圖；支援鍵盤與 Esc 關閉。
- 黑紅金風格、手機導覽與點選範圍調整。
- 五個主題標籤可一鍵複製，無剪貼簿權限時提供手動複製欄位。
- 分享預覽資訊、標準網址與網站圖示。

## 檔案

核心 8 個檔案放在儲存庫根目錄：`index.html`、`style.css`、`site.js`、`favicon.svg`、`logo.png`、`seraphina.jpg`、`character-sheet.png`、`README.md`。

## 部署方式

更新透過獨立分支與 Pull request 保留修改紀錄，驗收後合併至 main。
檢查 Pull request 的 Files changed，確認後按 Merge pull request → Confirm merge。
既有 GitHub Pages 流程會依 main 的更新部署；到 Actions 確認部署成功。
公開網址：https://seraphinanightshade1112.github.io/Seraphina/

## 驗收

- 桌機與手機：無橫向跑版，導覽能定位到關於、角色設定、頻道與社群。
- 三張圖片正常載入，角色設定預覽不裁切。
- 點選設定圖後可全圖／細節切換、捲動；Esc 或關閉後返回原圖入口。
- 標籤複製成功會顯示提示，權限拒絕時可手動複製。
- Twitch、YouTube、LINKGOODS、Discord 與原圖入口保留。

這是純靜態網站，無需新增付費服務或啟動 Codespaces。

## 公開資料擴充（2026-11-16）

新增人物小檔案、開台公告入口、三支可點選載入的精選影片、X／棉花糖、看台提醒與 FAQ、聯動信箱及官方支持入口。
內容依 `CONTENT-SOURCES.md` 的來源核對。另附 `sitemap.xml` 與 `404.html`；網站仍為純靜態，無需登入或付費服務。


## 每日訪客統計

頁尾以台灣日期顯示本站每日瀏覽器估算；同一瀏覽器跨頁或重新整理每日計一次，無痕、清除資料及跨裝置可能另計。資料從加入功能後開始，不回推過去流量。

前端檔案：`visitors.js`、`visitors.css`。後端為既有 Sites 訪客服務，本站識別為 `seraphina`，與其他網站分開計數。`localStorage` 保存本站當日隨機識別碼及已計數狀態；後端只保存每日加密雜湊，不保存原始 UUID 或 IP，沿用 31 天清理規則。服務不可用時顯示「暫無資料」，不影響其餘網站功能。

