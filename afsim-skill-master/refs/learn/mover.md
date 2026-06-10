---
source: demos/training/movers.txt
date: 2026-06-10
category: mover
---

## 来源: demos/training/movers.txt (mover)

文档标题: 运动组件 / 航迹 / 航路 / 速度 / 高度

---

## 一、运动组件类型概览

| 运动组件类型 | 适用平台 | 主要特点 |
|-------------|----------|----------|
| `WSF_AIR_MOVER` | 飞机、飞行器 | 标准空中运动，支持航路规划 |
| `WSF_GUIDED_MOVER` | 导弹、制导武器 | 支持多阶段推进、气动控制 |
| `WSF_STRAIGHT_LINE_MOVER` | 导弹 | 直线追击，计算简单高效 |
| `WSF_P6DOF_MOVER` | 高性能飞机 | 六自由度运动，精确飞行模型 |

---

## 二、基础运动组件配置

### 代码片段 1 - WSF_AIR_MOVER（基础配置）

```text
platform_type BOMBER WSF_PLATFORM
   icon bomber
   
   mover WSF_AIR_MOVER
   end_mover
end_platform_type
```

### 代码片段 2 - WSF_AIR_MOVER（带参数配置）

```text
platform_type TARGET_TYPE WSF_PLATFORM
   side blue
   icon F-18E
   radar_signature FIGHTER_RADAR_SIGNATURE
   
   mover WSF_AIR_MOVER
      debug
      print_route true
      maximum_radial_acceleration 150 g
      maximum_linear_acceleration 150 g
   end_mover
end_platform_type
```

### 代码片段 3 - WSF_STRAIGHT_LINE_MOVER（导弹直线运动）

```text
platform_type LARGE_SAM WSF_PLATFORM
  icon SA-10_Missile
  
  mover WSF_STRAIGHT_LINE_MOVER
     average_speed                 2643.0 kts  # mach 4
     maximum_lateral_acceleration  20.0 g
     guidance_mode                 lead_pursuit
  end_mover
  
  processor fuse WSF_AIR_TARGET_FUSE
     max_time_of_flight_to_detonate  37.0 sec  # 25 nm range
  end_processor
  
  processor seeker WSF_PERFECT_TRACKER
     update_interval  0.5 s
  end_processor
end_platform_type
```

---

## 三、航路定义

### 代码片段 4 - 平台航路配置

```text
platform blue_1 BLUE_PLATFORM
   route 
      position   21.320n  158.50w  altitude 6000.0 ft  speed 500.0 kts
      position   21.320n  157.90w  altitude 10000.0 ft speed 500.0 kts
      position   21.520n  157.90w  altitude 8000.0 ft  speed 500.0 kts
      position   21.520n  157.60w  altitude 6000.0 ft  speed 500.0 kts
      position   21.320n  157.60w  altitude 7000.0 ft  speed 500.0 kts
      position   22.120n  158.20w  altitude 8000.0 ft  speed 500.0 kts    
      position   22.120n  157.30w  altitude 6000.0 ft  speed 500.0 kts   
      position   21.720n  157.90w  altitude 7000.0 ft  speed 500.0 kts
      position   21.920n  158.20w  altitude 8000.0 ft  speed 500.0 kts
      position   21.320n  158.20w  altitude 6000.0 ft  speed 500.0 kts
      position   21.320n  158.50w  altitude 8000.0 ft  speed 500.0 kts   
   end_route
end_platform
```

### 代码片段 5 - 带外推的航路

```text
platform_type INTRUDER WSF_PLATFORM
   icon mig-25
   
   add mover WSF_AIR_MOVER
      route
         position 42n 102w altitude 20000 ft speed 3000 km/hr 
         position 38n 98w altitude 20000 ft speed 3000 km/hr extrapolate
      end_route
   end_mover
end_platform_type
```

### 代码片段 6 - 卫星平台航路（高海拔）

```text
platform blue_2 BLUE_PLATFORM
   route 
      position   21.33n  158.50w  altitude 99.5 km  speed 400.0 kts
      position   21.33n  157.90w  altitude 100.5 km speed 450.0 kts
   end_route
end_platform
```

---

## 四、飞行航路定义

### 代码片段 7 - 直角坐标系航路

```text
run
   flight_route
      # (X, Y, Z Position) (Speed)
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

### 代码片段 8 - 偏移量航路

```text
route detector_route
   label start offset 0 5 km speed 200 km/h  
   offset -5 0 km   
   offset 0 -5 km  
   goto start
end_route

platform_type DETECTOR WSF_PLATFORM
   add mover WSF_AIR_MOVER
   end_mover
   
   on_initialize
      double latitude = 40;
      double longitude = -100;
      double altitude = 2000;
      double heading = 0;
      
      latitude = latitude + RANDOM.Uniform(-1, 1);
      longitude = longitude + RANDOM.Uniform(-1, 1);
      altitude = altitude + RANDOM.Uniform(-2000, 2000);
      heading = RANDOM.Uniform(0, 359);
      
      PLATFORM.SetLocation(latitude, longitude, altitude);
      PLATFORM.SetHeading(heading);
      PLATFORM.SetRoute("detector_route");
   end_on_initialize
end_platform_type
```

---

## 五、WSF_GUIDED_MOVER（制导运动）

### 代码片段 9 - 炸弹制导运动

```text
platform_type RED_GPS_BOMB_1 WSF_PLATFORM
   icon gps_bomb
   
   mover WSF_GUIDED_MOVER
      aero RED_GPS_BOMB_1_AERO
      mass 500 lbs
      update_interval 0.5 s
   end_mover
end_platform_type
```

### 代码片段 10 - 滑翔炸弹运动

```text
platform_type RED_GLIDE_BOMB_1 WSF_PLATFORM
   icon glide_bomb
   
   mover WSF_GUIDED_MOVER
      aero RED_GLIDE_BOMB_1_AERO
      mass 250 lbs
      update_interval 0.5 s
   end_mover
end_platform_type
```

---

## 六、速度和高度相关脚本

### 代码片段 11 - 获取平台速度

```text
script double WARLOCK_GetSpeed()
   writeln("The speed of ", PLATFORM.Name(), " is ", PLATFORM.Speed(), " m/s.");
   return PLATFORM.Speed();
end_script
```

### 代码片段 12 - 动态设置位置和航向

```text
on_initialize
   double latitude = 40;
   double longitude = -100;
   double altitude = 2000;
   double heading = 0;
   
   latitude = latitude + RANDOM.Uniform(-1, 1);
   longitude = longitude + RANDOM.Uniform(-1, 1);
   altitude = altitude + RANDOM.Uniform(-2000, 2000);
   heading = RANDOM.Uniform(0, 359);
   
   PLATFORM.SetLocation(latitude, longitude, altitude);
   PLATFORM.SetHeading(heading);
   PLATFORM.SetRoute("detector_route");
end_on_initialize
```

---

## 七、单位转换参考

| 单位类型 | 常用单位 | 转换关系 |
|----------|----------|----------|
| 速度 | kts (节) | 1 kts = 1.852 km/h = 0.5144 m/s |
| 速度 | km/h | 1 km/h = 0.2778 m/s |
| 速度 | m/s | 基础单位 |
| 高度 | ft (英尺) | 1 ft = 0.3048 m |
| 高度 | m (米) | 基础单位 |
| 高度 | km (公里) | 1 km = 1000 m |
| 距离 | nm (海里) | 1 nm = 1852 m |

---

## 八、运动组件参数速查

### WSF_AIR_MOVER 参数

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `debug` | 启用调试模式 | - |
| `print_route` | 打印航路信息 | true |
| `maximum_radial_acceleration` | 最大径向加速度 | 150 g |
| `maximum_linear_acceleration` | 最大线性加速度 | 150 g |

### WSF_STRAIGHT_LINE_MOVER 参数

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `average_speed` | 平均速度 | 2643.0 kts |
| `maximum_lateral_acceleration` | 最大横向加速度 | 20.0 g |
| `guidance_mode` | 制导模式 | lead_pursuit |

### WSF_GUIDED_MOVER 参数

| 参数 | 说明 | 示例值 |
|------|------|--------|
| `aero` | 气动模型引用 | RED_GPS_BOMB_1_AERO |
| `mass` | 质量 | 500 lbs |
| `update_interval` | 更新间隔 | 0.5 s |
| `integration_timestep` | 积分时间步长 | 0.01 sec |

### 航路位置参数

| 参数 | 说明 | 格式示例 |
|------|------|----------|
| `position` | 航点位置 | `21.320n 158.50w altitude 6000 ft speed 500 kts` |
| `extrapolate` | 外推标记 | 在最后一个航点后添加 |
| `speed` | 航段速度 | 500 kts / 3000 km/h |
| `altitude` | 高度 | 6000 ft / 100 km |