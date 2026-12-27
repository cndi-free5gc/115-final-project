# 115-final-project

> 繳交 final project 前，請先閱讀 [READ_FIRST.md](READ_FIRST.md)。

## （第 2 組：free5GC 主備高可用性實驗與設計）

本專案實作 free5GC 主備高可用性（Active/Backup HA）架構，目標是在網路功能故障時維持既有的 PDU Session。在單節點 Kubernetes 環境中，AMF 與 SMF 的備援容器取得檔案鎖後，從檢查點還原狀態。N2 Relay 與 UPF 則由各自的備援 Pod 接手，分別維持 SCTP 連線與恢復封包轉送。MongoDB 採用三成員副本集，主節點故障時由其餘兩個成員選出新主節點，恢復需經多數成員確認的寫入。
