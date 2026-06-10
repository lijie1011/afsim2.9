---
source: demos/platforms.txt
date: 2026-06-10
category: platform
---

## 来源: demos/platforms.txt (platform)

文档标题: AFSIM Platform Types / Vehicle Signatures / Radar Signature

### 代码片段 1 - 战斗机平台类型 (P6DOF)

```text
platform_type  FA-LGT  WSF_PLATFORM
   radar_signature    SIMPLE_FIGHTER_RCS
   infrared_signature SIMPLE_FIGHTER_IR_SIG
   optical_signature  SIMPLE_FIGHTER_OPTICAL_SIG
   spatial_domain     air
   side               green
   icon               f16
   category           aircraft

   mover WSF_P6DOF_MOVER
      p6dof_object_type   FA-LGT
      update_interval     0.01 sec
      event_core_data             30 Hz
      event_kinematic_data        30 Hz
      event_engine_fuel_data      10 Hz
      event_autopilot_data        10 Hz
      event_autopilot_limits_data  1 Hz
      event_control_inputs_data   20 Hz
      event_control_surfaces_data 20 Hz
      event_force_moment_data     20 Hz
   end_mover
end_platform_type
```

### 代码片段 2 - 战斗机平台类型 (AIR_MOVER)

```text
platform_type FIGHTER WSF_PLATFORM 
   icon f-18
   
   infrared_signature AIR_TARGET_INFRARED_SIGNATURE
   optical_signature AIR_TARGET_OPTICAL_SIGNATURE
   radar_signature AIR_TARGET_RADAR_SIGNATURE
   
   processor data_mgr WSF_TRACK_PROCESSOR
      purge_interval       60 sec
      internal_link task_mgr
   end_processor
  
   processor task_mgr WSF_TASK_PROCESSOR
   end_processor
   
   comm cmdr_net TEAM_DATALINK
      network_name <local:slave>
      internal_link data_mgr
      internal_link task_mgr
   end_comm
   
   mover WSF_AIR_MOVER 
      maximum_speed 1400 mph
      maximum_altitude 50000 ft
      minimum_altitude 500 ft
      maximum_turn_rate 360 deg/min
   end_mover
   
   weapon agm AGM
      maximum_quantity 6
      quantity 6
   end_weapon
   
   weapon aam AAM
      maximum_quantity 6
      quantity 6
   end_weapon
   
   sensor FighterSensor SCOUT_RADAR
     on
     internal_link data_mgr
     ignore_same_side
   end_sensor
   
end_platform_type
```

### 代码片段 3 - SAM 发射器平台

```text
platform_type LAUNCHER_TYPE WSF_PLATFORM
   side red
   icon SA-10_Launcher

   comm comm WSF_COMM_TRANSCEIVER
      internal_link operator
   end_comm

   processor operator WSF_TASK_PROCESSOR
   end_processor

   weapon lrsam LRSAM
     quantity 1
   end_weapon

end_platform_type
```

### 代码片段 4 - 目标追踪雷达平台

```text
platform_type TRACKER_TYPE WSF_PLATFORM
   side red
   icon Flap_Lid

   comm comm WSF_COMM_TRANSCEIVER
      internal_link operator
   end_comm

   sensor find WSF_GEOMETRIC_SENSOR
      ignore_same_side
      frame_time 10 sec
      reports_location
      on
      track_quality 0.5
      internal_link tracker
   end_sensor

   sensor ttr LRSAM_TTR
      on
      internal_link tracker
   end_sensor

   processor tracker WSF_TRACK_PROCESSOR
   end_processor

   processor operator WSF_TASK_PROCESSOR
      show_state_transitions
      evaluation_interval DETECTED 0.5 sec
      state DETECTED
         next_state TRY_TO_ACQUIRE
            return StartTracking(TRACK, "DUMMY", PLATFORM.Sensor("ttr"), "SEARCH");
         end_next_state
      end_state
      ...
   end_processor
end_platform_type
```

### 代码片段 5 - 巡航目标平台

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

### 代码片段 6 - 导弹平台类型 (SAM-MR)

```text
platform_type  SAM-MR  WSF_PLATFORM
   radar_signature    SIMPLE_FIGHTER_RCS
   infrared_signature SIMPLE_FIGHTER_IR_SIG
   optical_signature  SIMPLE_FIGHTER_OPTICAL_SIG
   spatial_domain     air
   side               green
   icon               aim120b
   category           weapon

   sensor missile_seeker SIMPLE_GENERIC_SEEKER
      on
      category       missile_seeker
      internal_link  data_mgr
      internal_link  seeker_activation
   end_sensor
   
   processor guidance WSF_SIX_DOF_GUIDANCE_COMPUTER
      update_interval 0.01 sec
      phase LAUNCH_GUIDANCE
         time_constant                   0.1 sec
         proportional_navigation_gain    0
         velocity_pursuit_gain           0
         g_bias                          0
         next_phase MIDCOURSE when phase_time > 3 sec
      end_phase
      ...
   end_processor
   
   processor data_mgr WSF_TRACK_PROCESSOR
      on
      master_track_processor
      update_interval 0.01 sec
      purge_interval  1 sec
   end_processor

   processor fuse WSF_AIR_TARGET_FUSE
      use_current_target
      update_interval           0.1 sec
      fine_update_interval      0.05 sec
      gross_proximity_range     500 ft
      detonate_below_height_agl 20.0 ft
      detonate_below_height_msl 20.0 ft
      maximum_time_of_flight    600.0 sec
   end_processor
   
end_platform_type
```

### 代码片段 7 - 轰炸机平台 (B-FW)

```text
platform_type  B-FW  WSF_PLATFORM
   radar_signature       SIMPLE_FIGHTER_RCS
   infrared_signature    SIMPLE_FIGHTER_IR_SIG
   optical_signature     SIMPLE_FIGHTER_OPTICAL_SIG
   spatial_domain  air
   side            green
   icon            b2

   mover WSF_P6DOF_MOVER
      p6dof_object_type B-FW
      update_interval   0.01 sec
      event_core_data             30 Hz
      event_kinematic_data        30 Hz
      event_engine_fuel_data      10 Hz
      event_autopilot_data         5 Hz
      event_autopilot_limits_data  1 Hz
      event_control_inputs_data    5 Hz
      event_control_surfaces_data  5 Hz
      event_force_moment_data      5 Hz	  
   end_mover
end_platform_type
```

---

## 来源: training/platforms.txt (platform)

### 代码片段 8 - 大型 SAM 平台

```text
platform_type SINGLE_LARGE_SAM WSF_PLATFORM
   icon TWIN_BOX
   category ENGAGEMENT

   infrared_signature    VEHICLE_INFRARED_SIGNATURE
   optical_signature     VEHICLE_OPTICAL_SIGNATURE
   radar_signature       VEHICLE_RADAR_SIGNATURE

   track_manager
      filter FILTER_TACTICS end_filter
   end_track_manager

   comm cmdr_net TEAM_DATALINK
      network_name <local:slave>
      internal_link data_mgr
      internal_link task_mgr
   end_comm

   comm sub_net TEAM_DATALINK
      network_name <local:master>
      internal_link data_mgr
      internal_link task_mgr
   end_comm

   zone full_kinematic
      circular
         maximum_altitude 30 km
         maximum_radius   25 nm
   end_zone

   sensor acq ACQ_RADAR
      on
      internal_link data_mgr
   end_sensor

   sensor ttr TTR_RADAR
   end_sensor

   weapon sam LARGE_SAM
      quantity 16
   end_weapon

   processor data_mgr WSF_TRACK_PROCESSOR
      purge_interval 60 seconds
   end_processor

   processor task_mgr WSF_TASK_PROCESSOR
   end_processor
end_platform_type
```

### 代码片段 9 - SAM 发射器

```text
platform_type LARGE_SAM_LAUNCHER WSF_PLATFORM
   icon SA-10_Launcher

   comm blue_comm TEAM_DATALINK 
      network_name blue_net
      internal_link data_mgr
      internal_link task_mgr
   end_comm

   processor data_mgr WSF_TRACK_PROCESSOR
      purge_interval       60 sec
   end_processor

   processor task_mgr WSF_TASK_PROCESSOR
   end_processor

   weapon sam LARGE_SAM
      quantity 4
   end_weapon
end_platform_type
```

### 代码片段 10 - IADS 指挥官

```text
platform_type IADS_CMDR WSF_PLATFORM
   icon C4I

   infrared_signature    VEHICLE_INFRARED_SIGNATURE
   optical_signature     VEHICLE_OPTICAL_SIGNATURE
   radar_signature       VEHICLE_RADAR_SIGNATURE

   processor data_mgr IADS_CMDR_DATA_MGR
   end_processor

   processor task_mgr IADS_CMDR_TASK_MGR
      operating_level ENGAGE 1
      script_variables
         WsfDraw mDraw = WsfDraw();
      end_script_variables
      execute at_interval_of 10 sec
         mDraw.SetColor(1.0, 0.0, 1.0);
         mDraw.SetDuration(10.0);
         foreach(WsfTask task in PROCESSOR.ReceivedTaskList())
         {
            WsfTrack track = PLATFORM.MasterTrackList().Find(task.LocalTrackId());
            if (track.IsValid())
            {
               WsfPlatform plat = WsfSimulation.FindPlatform(track.TargetIndex());
               if (plat.IsValid())
               {
                  mDraw.BeginLines();
                     mDraw.Vertex(PLATFORM);
                     mDraw.Vertex(plat);
                  mDraw.End();
               }
            }
         }
      end_execute
   end_processor
end_platform_type
```

### 代码片段 11 - SAM 营级平台

```text
platform_type LARGE_SAM_BATTALION WSF_PLATFORM
   icon TWIN_BOX
   category ENGAGEMENT

   infrared_signature    VEHICLE_INFRARED_SIGNATURE
   optical_signature     VEHICLE_OPTICAL_SIGNATURE
   radar_signature       VEHICLE_RADAR_SIGNATURE

   track_manager
      filter FILTER_TACTICS end_filter
   end_track_manager

   zone full_kinematic
      circular
         maximum_altitude 30 km
         maximum_radius   25 nm
   end_zone

   processor data_mgr WSF_TRACK_PROCESSOR
      purge_interval 60 seconds
   end_processor

   processor task_mgr LARGE_SAM_BATTALION_TASK_MGR
   end_processor
end_platform_type
```