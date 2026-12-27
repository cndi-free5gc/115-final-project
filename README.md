# 115-final-project

> 繳交 final project 前，請先閱讀 [READ_FIRST.md](READ_FIRST.md)。

## （第 5 組：Implementing Usage Monitoring Control in free5GC for Subscription-Based Fair Usage Policy Throttling）

description：This project implements 3GPP Usage Monitoring Control (TS 29.512) end to end in free5GC. The PCF reads each subscriber's usage limit from the UDR and sends a usage monitoring decision to the SMF; the SMF installs a monitoring URR on the UPF and reports the usage back; the PCF deducts it, stores the remaining quota in the UDR, and lowers the Session-AMBR according to configurable fair-usage rules (per DNN/S-NSSAI profile, with monthly reset). The new rate is enforced on the UPF with a PFCP QER update and delivered to the gNB and UE through a network-initiated PDU Session Modification (free-ran-ue was extended for this). A web console shows the remaining quota, the Session-AMBR on each node and the UE throughput live; in the demo a 20 Mbps download drops to 10 Mbps at 50% quota and to 1 Mbps when the quota runs out.
