# 115-final-project

> 繳交 final project 前，請先閱讀 [READ_FIRST.md](READ_FIRST.md)。

## （第 1 組：free5GC DB 操作抽象化）

本專題旨在降低 free5GC 業務邏輯與特定資料庫的耦合，透過 Database Interface、Factory 與獨立 Backend 實作，讓 NRF、UDR、PCF、CHF、BSF、SCP 及 Webconsole 支援 MongoDB 與 PostgreSQL，並可透過設定切換資料庫。其餘未修改的 NF 保留原有實作，以固定版本整合成完整 free5GC 原始碼。
