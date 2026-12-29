# 115-final-project

> 繳交 final project 前，請先閱讀 [READ_FIRST.md](READ_FIRST.md)。

## （第 4 組：free5GC URSP 功能實作與多 PDU Session 選擇驗證）

free5GC 原本缺少完整的 UE Policy Control 流程，無法將 URSP（UE Route Selection Policy）下發給 UE。本專題在 AMF 與 PCF 補齊可開關的 URSP 功能：AMF 在 UE 註冊後向 PCF 建立 UE Policy Association，並處理刪除與異常恢復；PCF 產生 URSP 規則，經 AMF 以 NAS 訊息下發給 UE，並追蹤 UE 的回覆與逾時重送。

開發期間以 ClaudIA 修改版 UERANSIM 進行端到端測試，UE 註冊後可自動完成 Association 建立、URSP 下發並回覆 COMPLETE，去註冊時刪除 Association；UE 也能依 URSP 以指令建立第二條 mec PDU Session。下發狀態以 Prometheus 與 Grafana 呈現。