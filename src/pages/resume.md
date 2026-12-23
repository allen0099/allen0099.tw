---
layout: ../layouts/Base.astro
lang: zh-Hant
toc: true
title: 履歷 — allen0099
description: allen0099 的履歷，後端／維運工程師。
---

# allen0099

後端／維運工程師 · [hi@allen0099.tw](mailto:hi@allen0099.tw) · [github.com/allen0099](https://github.com/allen0099)<span class="no-print"> · <button type="button" class="link-btn" onclick="print()">列印／存成 PDF</button></span>

## 自我介紹

專注於後端系統設計與維運，具備多年 Python 後端實務經驗，熟悉 Flask 與 FastAPI，並能在 Docker 與 Kubernetes 環境中部署與維護企業級服務。曾主導 DevSecOps 平台後端重構與 SSO 架構整合，近年負責政府專案的高可用架構、離線交付與資安強化，對系統模組化設計、可維運性與安全性有實務經驗。

## 工作經驗

### 後端／維運工程師 — 易勝資訊（資訊工業策進會） <small>2022 年 9 月 – 現在</small>

- DevSecOps 整合平台後端
  - v2 正式版（Flask）：
    - 主導串接 Keycloak 單一登入，取代各服務各自維護帳號密碼的做法，並沿用至 v3
    - 支援 GitLab 17 升級並建立版本發佈流程，持續發版至 v2.20
  - v3 新版（FastAPI，2024 年從零重寫）：
    - 設計可插拔的 plugin 架構，依客戶需求整合 SonarQube、Semgrep、Checkmarx、SBOM 漏洞掃描與 AI 輔助漏洞修補
    - 主導 BFF 安全架構改造（Cookie session、CSRF、敏感操作重新驗證），並導入 OpenTelemetry 分散式追蹤
    - 將共通能力拆成 5 個可獨立發版的共用套件，供多個專案重複使用
- 政府機關捐贈媒合平台（2026 年，後端與維運負責人）
  - 約五個月從零到正式上線，主導後端架構，涵蓋捐款、對帳、捐贈證明與受贈資格審核
  - 設計高可用架構（PostgreSQL 同步複寫 RPO = 0、Redis Sentinel、VIP 切換），建立滾動升級、時間點還原與災難復原演練流程
  - 個資保護：身分證影像以獨立金鑰加密並支援輪替，敏感操作留存稽核紀錄；依機關規範完成主機強化與日誌審查
- 政府專案：線上計畫書系統後端
  - 串接 Keycloak 提供 Google 登入，並讓使用者產出 PDF／Word 報表，在單一系統完成計畫書填寫
- 部署工具與離線交付
  - 將 Shell 部署腳本改寫為 Go 互動式安裝精靈，一鍵部署 GitLab、Keycloak、SonarQube 等 DevSecOps 服務
  - 支援離線環境交付（映像 bundle、可開機自動安裝 ISO），並開發 RKE2 叢集安裝與 Docker Compose 遷移工具
- 平台維運與 CI/CD
  - 透過 Rancher 維運內部 Kubernetes 開發平台，負責叢集管理、版本升級與問題排查
  - 撰寫共用 GitLab CI 範本（建置、映像掃描、部署），讓不熟 CI 的團隊也能完成建置與部署
  - 導入自架 Renovate 自動更新各專案相依套件，並建立內部 npm／PyPI 套件庫，統一加上 SAST、Secret Detection 與相依套件稽核
  - 支援部門內其他專案的部署與維運：建立部署腳本與自動部署 CI、AWS ECS 部署流程，以及 Keycloak 登入主題的建置與上線

### 助理工程師 — 財團法人電信技術中心 國家通訊領域軟體安全實驗室 <small>2021 年 9 月 – 2022 年 9 月</small>

- 開發國家通訊領域軟體安全 SSDLC 檢測平台
  - 以 Django REST framework 開發 RESTful API，以提供標準 JSON 格式資料
  - 運用 Docker Compose 建立統一的開發環境，避免開發環境不一致
  - 利用 React.js + Next.js 進行前端開發，配合 SWR 套件串接後端資料
  - 部署 CI/CD 工具搭配分散式架構進行自動化資安工具檢測
- 實驗室網頁架設
  - 以 Django 框架開發入口網站，並整合前端 Bootstrap 框架，提供使用者良好的操作體驗
  - 運用 Nginx 進行反向代理，將服務部署至 Azure 雲端，並設定 SSL 憑證讓網頁能獲得更佳的安全性
- 資安檢測工具研究
  - 熟悉 WhiteSource、Seeker 等 SCA、SAST、IAST 軟體安全開發相關檢測工具使用及報告分析

### 後端工程師 — 淡江大學總務處 <small>2020 年 6 月 – 2021 年 3 月</small>

- 架設校務學士服租借系統
  - 利用 PHP Laravel 進行後端邏輯處理並運用 MySQL 資料庫串接，配合前端進行系統開發
- 完成打卡考勤系統
  - 以 Flask 作為後端框架，提供前端需求的 RESTful API 並匯出打卡資訊報表
  - 介接第三方打卡機廠商的 Microsoft SQL 資料庫來整理打卡資料

## 開源貢獻

- **[FastAPI-CacheX](https://github.com/allen0099/FastAPI-CacheX)** — 發佈於 PyPI（`fastapi-cachex`）的 FastAPI 快取套件，支援 Cache-Control、ETag／304、依路由或 tag 失效、Memory／Redis 後端，並維護中英文文件
- **[Keycloak](https://github.com/keycloak/keycloak)** — 官方繁體中文語系維護者，4 個 PR 已合併：新增繁體中文支援、修正管理介面在非英文語系下的按鈕文字截斷（2024），並推動語系代碼遷移至 zh-Hant／zh-Hans，實作舊代碼的相容 fallback（2025）；另開發與 Weblate 雙向同步、檢查中國大陸用語的翻譯輔助工具
- **[keycloak-altcha](https://github.com/allen0099/keycloak-altcha)** — 以 Java 開發的 Keycloak 擴充，為登入及重設密碼加入 ALTCHA proof-of-work CAPTCHA，不需 secret key 或第三方服務
- **[keycloak-event-webhook](https://github.com/allen0099/keycloak-event-webhook)** — 以 Java 開發的 Keycloak event listener，將使用者與管理事件以 Standard Webhooks 格式簽章後推送到指定 HTTP 端點；於交易提交後由背景執行緒送出，不影響登入速度
- **[keycloak-min-password-spi](https://github.com/allen0099/keycloak-min-password-spi)** — 以 Java 開發的 Keycloak 密碼原則擴充，加入「密碼最短使用期限」，在期限內禁止使用者再次變更密碼；管理員重設與臨時密碼不受限制
- **[64Gram](https://github.com/TDesktop-x64/tdesktop)** — 非官方 Telegram 桌面客戶端（C++／Qt，3k+ stars），9 個 PR 已合併：截圖模式、按住 Ctrl 快速轉傳、資料夾拖曳排序、全域搜尋快捷鍵等
- **[blacklist](https://github.com/allen0099/blacklist)** — 以 Go 開發的 CLI，用 gitignore 語法過濾目錄，輸出可直接接 tar、rsync，或在 CI 中作為檢查

## 專案經驗

### [北市大選課小幫手](https://utc.allen0099.tw/) <small>2021 年 6 月 – 現在（持續開發中）</small>

- 臺北市立大學的課程查詢與排課工具：課程搜尋、我的課表與衝堂偵測、教師／班級／地點課表、校園行事曆與校園地圖
- 2021 年以 Python requests、lxml 爬蟲搭配 Flask 完成第一版；2025 年改寫為不需後端伺服器的架構
- 爬蟲（[utaipei-course-crawler](https://github.com/allen0099/utaipei-course-crawler)，TypeScript、cheerio）由 GitHub Actions 排程抓取課程、教師、地點、行事曆與公告，輸出 JSON 發布到 GitHub Pages
- 前端（[utaipei-course-web](https://github.com/allen0099/utaipei-course-web)）以 React 19、Vite、HeroUI、Tailwind CSS 開發，支援 PWA、匯出 `.ics` 行事曆與課表圖片，並於建置時為各路由產生 Open Graph 靜態頁

### HITCON 駭客喵喵 Telegram Bot <small>2021 年 5 月 – 2021 年 11 月</small>

- 利用第三方套件串接 Telegram API 獲取用戶資料，撰寫自動回覆的 ChatBot
- 整合傳統所使用的線上聊天平台 IRC 和 Telegram，讓使用者能在單一平台獲得良好體驗

## 演講經歷

- 2023/07/30 — [Keycloak 和 PostgreSQL 聯手實現 DevOps 工具一次登入 SSO](https://www.youtube.com/watch?v=v3CPmot2sl8)

## 專長與技能

- **後端：** Python（FastAPI、Flask、SQLAlchemy／SQLModel、taskiq）
- **資料庫：** PostgreSQL（Patroni 高可用、pgBackRest 備份還原）、Redis（Sentinel）
- **容器與維運：** Linux、Docker（Compose、Swarm）、Kubernetes（RKE2、Rancher、Longhorn）、Traefik、Nginx
- **CI/CD 與可觀測性：** GitLab CI、Renovate、Prometheus、Loki、OpenTelemetry
- **身分驗證：** Keycloak（SSO 整合、SPI 擴充開發）
- **資安掃描：** SonarQube、Semgrep、Syft／Grype（SAST、SBOM）
- **其他語言：** Go、TypeScript（React、Next.js、Vue 3）、Java、C++、Shell Script

## 學歷

### 淡江大學 資訊工程學系 — 工學學士 <small>2021 年 6 月畢業</small>

## 證照

- 救護技術員（EMT-1），有效期間 2025/11/30 – 2028/11/30
- 普通大客車駕照
