# 115-final-project

> 繳交 final project 前，請先閱讀 [READ_FIRST.md](READ_FIRST.md)。

## （第 3 組：free5GC IPv4 Framed Routing）

本專題依 3GPP TS 23.501 §5.6.14 為 free5GC 補上 IPv4 Framed Routing 支援：透過 WebConsole 設定訂閱者的 framed route，由 SMF 經 PFCP `Framed-Route IE` 下發給 UPF（gtp5g），讓 CPE 後方整個 LAN 網段能共用單一 PDU session 與 DN 雙向直連（無須 NAT）。實測 E2E 26/26、Negative test 3/3、WebConsole UI 驗收 16/16 皆通過。
