---
source: demos/training/platform_types.txt
date: 2026-06-10
category: platform_type
---

## 来源: demos/training/platform_types.txt (platform_type)

文档标题: 平台类型定义大全

---

## 一、平台类型分类体系

### 按空间域分类

| 空间域 | 运动组件 | 适用平台类型 |
|--------|----------|--------------|
| **空中 (Air)** | `WSF_AIR_MOVER` | 战斗机、轰炸机、预警机、直升机、无人机 |
| **地面 (Ground)** | `WSF_GROUND_MOVER` | 坦克、车辆、地面雷达、SAM发射架 |
| **水面 (Surface)** | `WSF_SURFACE_MOVER` | 舰船、快艇、水面平台 |
| **空间 (Space)** | `WSF_SPACE_MOVER` | 卫星、航天器 |
| **制导武器** | `WSF_GUIDED_MOVER` | 导弹、制导炸弹 |
| **直线运动** | `WSF_STRAIGHT_LINE_MOVER` | 弹道导弹 |
| **无制导** | `WSF_UNGUIDED_MOVER` | 普通炸弹 |
| **六自由度** | `WSF_P6DOF_MOVER` | 高性能飞机 |

### 按功能角色分类

| 角色类别 | 具体类型 | 典型用途 |
|----------|----------|----------|
| **作战飞机** | 战斗机、攻击机、轰炸机 | 空中优势、对地攻击 |
| **支援飞机** | 预警机、加油机、运输机 | 指挥控制、后勤保障 |
| **无人机** | UCAV、侦察无人机 | 侦察、打击 |
| **地面装备** | 坦克、装甲车、火炮 | 地面作战 |
| **海军舰艇** | 驱逐舰、护卫舰、潜艇 | 海上作战 |
| **导弹系统** | SAM、AAM、AGM | 防空、空战、对地攻击 |
| **传感器平台** | 雷达、ESM、光电 | 侦察监视 |
| **指挥节点** | C4I、通信节点 | 指挥控制 |

---

## 二、空中平台类型

### 2.1 战斗机

```text
platform_type FIGHTER WSF_PLATFORM
   icon f-18
   category aircraft
   spatial_domain air
   side blue
   
   infrared_signature FIGHTER_IR_SIG
   optical_signature FIGHTER_OPTICAL_SIG
   radar_signature FIGHTER_RCS_SIG
   
   mover WSF_AIR_MOVER
      maximum_speed 1400 mph
      maximum_altitude 50000 ft
      minimum_altitude 500 ft
      maximum_turn_rate 360 deg/min
   end_mover
   
   weapon aam MEDIUM_RANGE_RADAR_MISSILE
      quantity 6
   end_weapon
   
   sensor radar FIGHTER_RADAR
      on
      internal_link data_mgr
   end_sensor
   
   processor data_mgr WSF_TRACK_PROCESSOR
   end_processor
   
   processor task_mgr WSF_TASK_PROCESSOR
   end_processor
end_platform_type
```

### 2.2 轰炸机

```text
platform_type BOMBER WSF_PLATFORM
   icon bomber
   category aircraft
   spatial_domain air
   
   infrared_signature BOMBER_IR_SIG
   optical_signature BOMBER_OPTICAL_SIG
   radar_signature BOMBER_RCS_SIG
   
   mover WSF_AIR_MOVER
   end_mover
   
   weapon gps_bomb RED_GPS_BOMB_1
      quantity 4
   end_weapon
end_platform_type
```

### 2.3 预警机

```text
platform_type AWACS WSF_PLATFORM
   icon e3
   category aircraft
   spatial_domain air
   
   mover WSF_AIR_MOVER
      maximum_speed 500 kts
      maximum_altitude 35000 ft
   end_mover
   
   sensor awacs_radar AWACS_RADAR
      on
      one_m2_detect_range 400 nm
   end_sensor
   
   comm data_link TEAM_DATALINK
      network_name awacs_net
   end_comm
end_platform_type
```

### 2.4 UCAV (无人作战飞机)

```text
platform_type UCAV WSF_PLATFORM
   icon predator
   category uav
   spatial_domain air
   
   mover WSF_AIR_MOVER
      maximum_speed 200 kts
      maximum_altitude 25000 ft
   end_mover
   
   weapon agm HELLFIRE_MISSILE
      quantity 8
   end_weapon
   
   sensor eopt UCAV_EOPT
      on
      internal_link data_mgr
   end_sensor
end_platform_type
```

---

## 三、地面平台类型

### 3.1 坦克

```text
platform_type TANK WSF_PLATFORM
   icon tank
   category ground_vehicle
   spatial_domain land
   
   mover WSF_GROUND_MOVER
      maximum_speed 45 mph
   end_mover
   
   weapon main_gun TANK_GUN
      quantity 40
   end_weapon
   
   armor TANK_ARMOR
      protection_level heavy
   end_armor
end_platform_type
```

### 3.2 地面雷达

```text
platform_type GROUND_RADAR WSF_PLATFORM
   icon radar
   category sensor
   spatial_domain land
   
   sensor search_radar ACQ_RADAR
      on
      one_m2_detect_range 200 nm
   end_sensor
   
   comm data_link TEAM_DATALINK
      network_name radar_net
   end_comm
end_platform_type
```

### 3.3 SAM 发射架

```text
platform_type SAM_LAUNCHER WSF_PLATFORM
   icon SA-10_Launcher
   category engagement
   spatial_domain land
   
   weapon sam LARGE_SAM
      quantity 4
   end_weapon
   
   comm comm WSF_COMM_TRANSCEIVER
      internal_link task_mgr
   end_comm
   
   processor task_mgr WSF_TASK_PROCESSOR
   end_processor
end_platform_type
```

### 3.4 车辆

```text
platform_type CAR WSF_PLATFORM
   icon car
   category ground_vehicle
   spatial_domain land
   
   mover WSF_GROUND_MOVER
      maximum_speed 100 mph
   end_mover
end_platform_type
```

---

## 四、水面平台类型

### 4.1 舰船

```text
platform_type SHIP WSF_PLATFORM
   icon ship
   category vessel
   spatial_domain surface
   
   mover WSF_SURFACE_MOVER
      maximum_speed 30 kts
   end_mover
   
   weapon sam SHIP_SAM
      quantity 16
   end_weapon
   
   sensor ship_radar NAVAL_RADAR
      on
      one_m2_detect_range 150 nm
   end_sensor
end_platform_type
```

---

## 五、空间平台类型

### 5.1 卫星

```text
platform_type SATELLITE WSF_PLATFORM
   icon satellite
   category space_asset
   spatial_domain space
   
   mover WSF_SPACE_MOVER
   end_mover
   
   sensor sar SATELLITE_SAR
      on
      resolution 0.5 m
   end_sensor
   
   comm downlink SATELLITE_COMM
   end_comm
end_platform_type
```

---

## 六、导弹平台类型

### 6.1 空对空导弹

```text
platform_type MEDIUM_RANGE_RADAR_MISSILE WSF_PLATFORM
   icon aim120b
   category missile
   spatial_domain air
   
   mover WSF_GUIDED_MOVER
      average_speed 1657 m/s
      maximum_lateral_acceleration 40 g
   end_mover
   
   processor guidance WSF_GUIDANCE_COMPUTER
      proportional_navigation_gain 4.0
   end_processor
   
   processor seeker WSF_RADAR_SEEKER
      update_interval 0.1 sec
   end_processor
   
   processor fuse WSF_AIR_TARGET_FUSE
      gross_proximity_range 500 ft
   end_processor
end_platform_type
```

### 6.2 地空导弹

```text
platform_type LARGE_SAM WSF_PLATFORM
   icon SA-10_Missile
   category missile
   spatial_domain air
   
   mover WSF_STRAIGHT_LINE_MOVER
      average_speed 2643 kts
      maximum_lateral_acceleration 20 g
      guidance_mode lead_pursuit
   end_mover
   
   processor fuse WSF_AIR_TARGET_FUSE
      max_time_of_flight_to_detonate 37 sec
   end_processor
   
   processor seeker WSF_PERFECT_TRACKER
      update_interval 0.5 s
   end_processor
end_platform_type
```

### 6.3 制导炸弹

```text
platform_type RED_GPS_BOMB_1 WSF_PLATFORM
   icon jdam
   category bomb
   spatial_domain air
   
   mover WSF_GUIDED_MOVER
      aero RED_GPS_BOMB_1_AERO
      mass 500 lbs
      update_interval 0.5 s
   end_mover
   
   weapon_effects BOMB_EFFECT
      radius_and_pk 50 m 0.9
   end_weapon_effects
end_platform_type
```

---

## 七、传感器平台类型

### 7.1 搜索雷达

```text
platform_type ACQ_RADAR WSF_PLATFORM
   icon radar
   category sensor
   spatial_domain land
   
   sensor radar ACQ_RADAR_SENSOR
      on
      one_m2_detect_range 100 nm
      scan_mode azimuth
      frame_time 10 sec
   end_sensor
   
   processor data_mgr WSF_TRACK_PROCESSOR
   end_processor
end_platform_type
```

### 7.2 目标追踪雷达

```text
platform_type TTR_RADAR WSF_PLATFORM
   icon Flap_Lid
   category sensor
   spatial_domain land
   
   sensor ttr TTR_RADAR_SENSOR
      on
      one_m2_detect_range 35 nm
   end_sensor
   
   processor tracker WSF_TRACK_PROCESSOR
   end_processor
end_platform_type
```

---

## 八、指挥控制平台

### 8.1 C4I 节点

```text
platform_type C4I_NODE WSF_PLATFORM
   icon C4I
   category command
   spatial_domain land
   
   comm data_link TEAM_DATALINK
      network_name command_net
   end_comm
   
   processor data_mgr WSF_TRACK_PROCESSOR
   end_processor
   
   processor task_mgr WSF_TASK_PROCESSOR
   end_processor
end_platform_type
```

---

## 九、平台类型属性速查

### 9.1 常用图标 (icon)

| 图标名称 | 对应平台 |
|----------|----------|
| `f-18` | 战斗机 |
| `f16` | 战斗机 |
| `f-22` | 隐身战斗机 |
| `bomber` | 轰炸机 |
| `e3` | 预警机 |
| `predator` | 无人机 |
| `tank` | 坦克 |
| `car` | 车辆 |
| `ship` | 舰船 |
| `satellite` | 卫星 |
| `radar` | 雷达 |
| `SA-10_Launcher` | SAM发射架 |
| `aim120b` | 中距导弹 |
| `SA-10_Missile` | SAM导弹 |
| `jdam` | 制导炸弹 |
| `C4I` | 指挥节点 |

### 9.2 常用类别 (category)

| 类别 | 说明 |
|------|------|
| `aircraft` | 飞机 |
| `missile` | 导弹 |
| `ground_vehicle` | 地面车辆 |
| `vessel` | 舰船 |
| `sensor` | 传感器 |
| `engagement` | 交战平台 |
| `command` | 指挥平台 |
| `space_asset` | 空间资产 |
| `uav` | 无人机 |

### 9.3 空间域 (spatial_domain)

| 空间域 | 说明 |
|--------|------|
| `air` | 空中 |
| `land` | 地面 |
| `surface` | 水面 |
| `space` | 空间 |

---

## 十、平台类型定义模板

### 通用模板

```text
platform_type <TYPE_NAME> WSF_PLATFORM
   icon <ICON_NAME>
   category <CATEGORY>
   spatial_domain <DOMAIN>
   side <SIDE>
   
   # 特征定义 (可选)
   infrared_signature <IR_SIG>
   optical_signature <OPT_SIG>
   radar_signature <RCS_SIG>
   
   # 运动组件 (必须)
   mover <MOVER_TYPE>
      # 运动参数
   end_mover
   
   # 武器 (可选)
   weapon <WEAPON_NAME> <WEAPON_TYPE>
      quantity <NUM>
   end_weapon
   
   # 传感器 (可选)
   sensor <SENSOR_NAME> <SENSOR_TYPE>
      on
      internal_link <PROCESSOR>
   end_sensor
   
   # 处理器 (可选)
   processor <PROC_NAME> <PROC_TYPE>
   end_processor
   
   # 通信 (可选)
   comm <COMM_NAME> <COMM_TYPE>
   end_comm
end_platform_type
```

### 武器平台模板

```text
platform_type <WEAPON_TYPE> WSF_PLATFORM
   icon <WEAPON_ICON>
   category missile
   spatial_domain air
   
   mover <MOVER_TYPE>
      average_speed <SPEED>
      maximum_lateral_acceleration <G_FORCE>
   end_mover
   
   processor guidance <GUIDANCE_TYPE>
      # 制导参数
   end_processor
   
   processor seeker <SEEKER_TYPE>
      update_interval <INTERVAL>
   end_processor
   
   processor fuse <FUSE_TYPE>
      # 引信参数
   end_processor
   
   weapon_effects <EFFECT_NAME>
      radius_and_pk <RADIUS> <PK>
   end_weapon_effects
end_platform_type
```

---

## 来源: swdev/src/cv/platforms.txt (platform_type)

### 十一、CV 项目平台类型

#### 11.1 隐身战斗机

```text
platform_type J-20 WSF_PLATFORM
   icon j-20
   category fighter
   
   mover WSF_AIR_MOVER
      roll_rate_limit               1 rad/sec
      default_linear_acceleration   1.0 g
      default_radial_acceleration   6.5 g
      default_climb_rate            400 fps
      maximum_speed                 1192.0 knots  # Mach 1.85
      maximum_altitude              59000 ft
      minimum_altitude              50 ft
      maximum_linear_acceleration   9 g
      at_end_of_path extrapolate
   end_mover
   
   fuel WSF_VARIABLE_RATE_FUEL
      rate 7.0 lb/s
      initial_quantity 19842 lb
      maximum_quantity 19842 lb
   end_fuel
end_platform_type
```

#### 11.2 F-22 战斗机

```text
platform_type F-22 WSF_PLATFORM
   icon f-22
   category fighter
   
   mover WSF_AIR_MOVER
      roll_rate_limit               1 rad/sec
      default_linear_acceleration   1.0 g
      default_radial_acceleration   6.5 g
      default_climb_rate            400 fps
      maximum_speed                 1095.3 knots  # Mach 1.7
      maximum_altitude              50000 ft
      minimum_altitude              5 m
      maximum_linear_acceleration   9 g
      at_end_of_path extrapolate
   end_mover
   
   fuel WSF_VARIABLE_RATE_FUEL
      rate 7.0 lb/s
      initial_quantity 14000 lb
      maximum_quantity 14000 lb
   end_fuel
   
   weapon agm MACH_4_MISSILE
      location 0 0 -5 m
      quantity 32
   end_weapon
   
   weapon acm MACH_5_MISSILE
      quantity 32
   end_weapon
   
   weapon aam AGM-154A
      quantity 4
   end_weapon
end_platform_type
```

#### 11.3 055 驱逐舰

```text
processor 055_DATA_MGR WSF_TRACK_PROCESSOR
   purge_interval            60 sec
end_processor

platform_type 055 WSF_PLATFORM
   icon luyang
   category Ship
   
   mover WSF_SURFACE_MOVER
      maximum_speed  300 m/s
   end_mover
   
   comm HQ-7_uplink WSF_COMM_TRANSCEIVER
   end_comm
   
   processor data_mgr 055_DATA_MGR
   end_processor
   
   weapon sam HQ-9
      location 0 0 -5 m
      quantity 32
   end_weapon
   
   weapon ssm YJ-18A
      location 0 0 -5 m
      quantity 16
      internal_link 3rd_party_mgr
   end_weapon
end_platform_type
```

#### 11.4 H16 航空母舰

```text
processor H16_DATA_MGR WSF_TRACK_PROCESSOR
   purge_interval            60 sec
end_processor

processor H16_TASK_MGR NAVAL_SAM_TACTICS
   on_initialize
      USE_ILLUMINATOR   = true;
      ILLUMINATOR_TYPE  = "FRONT_DOME";
      ILLUMINATOR_MODE  = "default";
      WEAPON_NAME       = "sam";
      ENVELOPE          = "half_kinematic";
   end_on_initialize
end_processor

platform_type H16 WSF_PLATFORM
   icon nimitz
   category Ship
   
   mover WSF_SURFACE_MOVER
      maximum_speed  27 kts
   end_mover
   
   radar_signature SHIP_RADAR_SIGNATURE
   
   comm datalink RED_DATALINK
      network_name <local:master>
      internal_link task_mgr
   end_comm
   
   comm HQ-10_uplink WSF_COMM_TRANSCEIVER
   end_comm
   
   processor data_mgr H16_DATA_MGR
      report_to commander via datalink
   end_processor
   
   processor task_mgr H16_TASK_MGR
      operating_level ENGAGE 1
   end_processor
   
   track_manager
      filter FILTER_TACTICS end_filter
   end_track_manager
   
   sensor top_plate TOP_PLATE
      on
      ignore_same_side
      internal_link data_mgr
   end_sensor
   
   sensor ill-1 FRONT_DOME
      category ILLUMINATOR
      on
      ignore_same_side
   end_sensor
   
   weapon sam HQ-10
      location 0 0 -5 m
      quantity 32
   end_weapon
   
   weapon asm YJ-17
      location 0 0 -5 m
      quantity 16
   end_weapon
   
   zone full_kinematic
      circular
         maximum_altitude 22 km
         maximum_radius   40 km
      end_zone
   
   zone half_kinematic
      circular
         maximum_altitude 22 km
         maximum_radius   20 km
      end_zone
end_platform_type
```

#### 11.5 KJ-500 预警机

```text
platform_type KJ500 WSF_PLATFORM
   icon awacs
   mover WSF_AIR_MOVER
   end_mover
end_platform_type
```

#### 11.6 J-10 战斗机

```text
platform_type J-10 WSF_PLATFORM
   icon j-10
   mover WSF_AIR_MOVER
   end_mover
end_platform_type
```