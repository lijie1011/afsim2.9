---
source: demos/comm.txt
date: 2026-06-10
category: comm
---

## 来源: demos/comm.txt (comm)

文档标题: Communication Transceiver / Data Link / Network Configuration

### 代码片段 1 - 指挥链路通信

```text
comm cmdr_net TEAM_DATALINK
   network_name <local:slave>
   internal_link data_mgr
   internal_link task_mgr
end_comm
```

### 代码片段 2 - 红方数据链路

```text
comm RED_DATALINK WSF_COMM_TRANSCEIVER
   transfer_rate      100 mbits/sec
end_comm
```

### 代码片段 3 - 内部通信链路

```text
comm comm WSF_COMM_TRANSCEIVER
   internal_link operator
end_comm
```

### 代码片段 4 - 平台间通信配置

```text
comm comm WSF_COMM_TRANSCEIVER
   internal_link operator
end_comm

sensor find WSF_GEOMETRIC_SENSOR
   internal_link tracker
end_sensor

sensor ttr LRSAM_TTR
   internal_link tracker
end_sensor

processor tracker WSF_TRACK_PROCESSOR
end_processor

processor operator WSF_TASK_PROCESSOR
end_processor
```