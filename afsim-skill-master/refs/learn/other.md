---
source: demos/other.txt
date: 2026-06-10
category: other
---

## 来源: demos/other.txt (other)

文档标题: Signatures / Mover / Scenario Setup / Event Configuration

### 代码片段 1 - 平台特征定义

```text
infrared_signature  VEHICLE_INFRARED_SIGNATURE
   constant  10 watts/steradian
end_infrared_signature

optical_signature   VEHICLE_OPTICAL_SIGNATURE
   constant  10 m^2
end_optical_signature

radar_signature     VEHICLE_RADAR_SIGNATURE
   constant  1 m^2
end_radar_signature
```

### 代码片段 2 - 雷达特征

```text
radar_signature 0dB_FuzzBall
   constant 0 dbsm
end_radar_signature

radar_signature FIGHTER_RADAR_SIGNATURE
   constant 1.0 m^2
end_radar_signature
```

### 代码片段 3 - 空中移动器配置

```text
mover WSF_AIR_MOVER 
   maximum_speed 1400 mph
   maximum_altitude 50000 ft
   minimum_altitude 500 ft
   maximum_turn_rate 360 deg/min
end_mover
```

### 代码片段 4 - 调试移动器配置

```text
mover WSF_AIR_MOVER
   debug
   print_route true
   maximum_radial_acceleration 150 g
   maximum_linear_acceleration 150 g
end_mover
```

### 代码片段 5 - 场景设置模板

```text
file_path .

include event_output.txt
include event_pipe.txt
include terrain.txt

include_once platforms/common.txt
include_once platforms/cmdr_players.txt
include_once platforms/radar_players.txt
include_once platforms/sam_players.txt
include_once platforms/blue_players.txt

include_once scenarios/nets_zones.txt
```

### 代码片段 6 - 标准设置配置

```text
file_path .

random_seed 142535

log_file output/$(CASE).log

start_date jun 20 2020

event_pipe
   file output/$(CASE).aer   
   enable P6DOF
end_event_pipe

include_once config/event_config.txt
include_once config/dis_config.txt

minimum_mover_timestep 1 ms
```

### 代码片段 7 - 飞行路线定义

```text
run
   flight_route
      0.0     0.0 100.0 m 200.0 m/sec
      2000.0     0.0 100.0 m 200.0 m/sec
      2020.0    20.0 100.0 m 200.0 m/sec
      2020.0 20020.0 100.0 m 200.0 m/sec
   end_flight_route

   output
      file fort.fr.6
      phase all
      items
         variable time format "%.2f"
         variable target_x units km format " %7.3f"
         variable target_y units km format " %7.3f"
         variable target_z units m
      end_items
   end_output
end_run
```

### 代码片段 8 - 平台定义示例

```text
platform  flight_lead_1  FLIGHT_LEAD
   side blue
   commander SELF
   position 06:07:05.68n 06:48:46.69e altitude 0 ft agl
end_platform

platform  Blue_1  STRIKER
   icon        F-22
   side        blue
   commander   flight_lead_1
   route
      position 00:08:18.00n 04:15:12.00e altitude 30000 ft msl speed 450 kts
      position 00:08:38.82n 00:06:12.26w altitude 30000 ft msl speed 450 kts
   end_route
   heading 270 deg
end_platform
```

### 代码片段 9 - 事件输出配置

```text
event_output
   file output/ad_hoc.evt
   enable all
end_event_output
```

### 代码片段 10 - 事件管道配置

```text
event_pipe
   file output/$(CASE).aer
   enable BEHAVIOR_TOOL
end_event_pipe
```