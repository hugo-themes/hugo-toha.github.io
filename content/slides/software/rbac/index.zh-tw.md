---
title: "中介層與 RBAC"
date: 2026-12-28
categories: ["軟體工程", "Software"]
access: public
description: ""
summary_points:
  - "中介層管線會先執行 authMiddleware（檢查 JWT 簽章與過期時間），再執行 rbacMiddleware（檢查角色允許清單）。"
  - "401 Unauthorized：未通過身分驗證，或缺少／已過期的憑證直接在 authMiddleware 被拒絕。"
  - "403 Forbidden：已通過身分驗證，但角色不在 rbacMiddleware 的允許清單內。"
  - "稽核紀錄與資源變更只會在連續通過兩道中介層後執行（回傳 200 OK）。"
  - "互動式 RBAC 權限矩陣與請求模擬器可即時驗證政策調整對管線結果的影響。"
---