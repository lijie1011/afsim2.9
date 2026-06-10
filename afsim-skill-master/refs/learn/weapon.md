---
source: demos/weapons.txt
date: 2026-06-10
category: weapon
---

## 来源: demos/weapons.txt (weapon)

文档标题: LRSAM Weapon / SAM-MR / AGM / AAM

### 代码片段 1 - LRSAM 导弹完整配置

```text
infrared_signature LRSAM_INFRARED_SIGNATURE
   constant 1 watts/steradian
end_infrared_signature

optical_signature  LRSAM_OPTICAL_SIGNATURE
   constant 1 m^2
end_optical_signature

radar_signature    LRSAM_RADAR_SIGNATURE
   constant 1 m^2
end_radar_signature

processor LRSAM_GUIDANCE WSF_GUIDANCE_COMPUTER
   guide_to_truth                      true
   phase LAUNCH
      guidance_delay                   100.0 sec
      next_phase TERMINAL when phase_time >= 0.8 sec
   end_phase
   phase TERMINAL
      proportional_navigation_gain     4.0
      g_bias                           1.0
   end_phase
end_processor

weapon_effects LRSAM_LETHALITY WSF_GRADUATED_LETHALITY
   radius_and_pk 100 m 0.9
end_weapon_effects

aero LRSAM_AERO WSF_AERO
   cd_zero_subsonic    0.10
   cd_zero_supersonic  0.25
   mach_begin_cd_rise  0.95
   mach_end_cd_rise    1.30
   mach_max_supersonic 4.00
   reference_area      0.159 m2
   cl_max             10.0
   aspect_ratio       16.0
end_aero

mover LRSAM_MOVER WSF_GUIDED_MOVER
   update_interval                  0.01 sec
   integration_timestep             0.01 sec
   stage 1
      aero                          LRSAM_AERO
      total_mass                    0.0078 kg
      empty_mass                    0.0001 kg
      thrust                        51479.4 nt
      thrust_duration               0.77 sec
   end_stage
   stage 2
      aero                          LRSAM_AERO
      total_mass                    1284.001 kg
      fuel_mass                     1284 kg
      thrust_duration               20.0 sec
      thrust                        157386.0 nt
      thrust_vectoring_time_limits  0.77 sec 5.0 sec
      thrust_vectoring_angle_limit  15 deg
   end_stage
   stage 3
      aero                          LRSAM_AERO
      total_mass                    854.0 kg
   end_stage
end_mover

platform_type LRSAM WSF_PLATFORM
   icon SA-10_Missile
   infrared_signature LRSAM_INFRARED_SIGNATURE
   optical_signature  LRSAM_OPTICAL_SIGNATURE
   radar_signature    LRSAM_RADAR_SIGNATURE
   weapon_effects LRSAM_LETHALITY
   mover LRSAM_MOVER
   processor guidance LRSAM_GUIDANCE
   processor seeker WSF_PERFECT_TRACKER
      update_interval 0.1 sec
   end_processor
   processor fuse WSF_AIR_TARGET_FUSE
      gross_proximity_range  100 km
      hit_proximity_range   90 km
   end_processor
end_platform_type

weapon LRSAM WSF_EXPLICIT_WEAPON
   cue_to_predicted_intercept true
   launched_platform_type LRSAM
   launch_delta_v 22.4 0 0 m/s
   tilt  89.9 degrees
   tilt 90.0 degrees
   tilt 89.999 degrees
   slew_mode azimuth
   azimuth_slew_limits -180 deg 180 deg
   quantity 4
   firing_delay   0.0 secs
   salvo_interval uniform minimum 3.0 secs maximum 5.0 secs
end_weapon
```

### 代码片段 2 - SAM-MR 武器配置

```text
weapon_effects SAM-MR_LETHALITY WSF_GRADUATED_LETHALITY
   radius_and_pk 250 ft 1.0
   allow_incidental_damage
end_weapon_effects

weapon SAM-MR_RB6-WEAPON WSF_EXPLICIT_WEAPON
   location  0.0 0.0 -5.0 ft
   launched_platform_type SAM-MR_RB6
   weapon_effects         SAM-MR_LETHALITY
end_weapon

weapon SAM-MR_PM6-WEAPON WSF_EXPLICIT_WEAPON
   location  0.0 0.0 -5.0 ft
   launched_platform_type SAM-MR_PM6
   weapon_effects         SAM-MR_LETHALITY
end_weapon
```

### 代码片段 3 - 空对空导弹挂载

```text
weapon aam AAM
   maximum_quantity 6
   quantity 6
end_weapon
```

### 代码片段 4 - 空对地导弹挂载

```text
weapon agm AGM
   maximum_quantity 6
   quantity 6
end_weapon
```

---

## 来源: training/weapons.txt (weapon)

### 代码片段 5 - 大型 SAM 导弹配置

```text
infrared_signature LARGE_SAM_INFRARED_SIGNATURE
   constant 1 watts/steradian
end_infrared_signature

optical_signature  LARGE_SAM_OPTICAL_SIGNATURE
   constant 1 m^2
end_optical_signature

radar_signature    LARGE_SAM_RADAR_SIGNATURE
   constant 1 m^2
end_radar_signature

platform_type LARGE_SAM WSF_PLATFORM
  icon SA-10_Missile

  infrared_signature LARGE_SAM_INFRARED_SIGNATURE
  optical_signature  LARGE_SAM_OPTICAL_SIGNATURE
  radar_signature    LARGE_SAM_RADAR_SIGNATURE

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

weapon_effects LARGE_SAM_EFFECT WSF_GRADUATED_LETHALITY
   radius_and_pk  100.0 m  0.7
end_weapon_effects

weapon LARGE_SAM WSF_EXPLICIT_WEAPON
   launched_platform_type LARGE_SAM
   maximum_request_count 10
   weapon_effects LARGE_SAM_EFFECT
   quantity               4
   firing_delay           0.5 sec
   salvo_interval         5.0 sec
   slew_mode              azimuth_and_elevation
   azimuth_slew_limits    -180.0 deg 180.0 deg
   elevation_slew_limits  10.0 deg  70.0 deg
end_weapon
```

### 代码片段 6 - 空对空导弹发射计算机

```text
launch_computer SIMPLE_MRM_AIR_TO_AIR_LAUNCH_COMPUTER WSF_AIR_TO_AIR_LAUNCH_COMPUTER
   load_table launch_computer_simple_mrm_table.txt
end_launch_computer
```

### 代码片段 7 - 带发射计算机的武器配置

```text
include_once simple_mrm.txt
include_once launch_computer_simple_mrm.txt

weapon SIMPLE_MRM_WEAPON_LC SIMPLE_MRM_WEAPON
   launch_computer SIMPLE_MRM_AIR_TO_AIR_LAUNCH_COMPUTER
   end_launch_computer
end_weapon
```

### 代码片段 8 - SAM 发射计算机脚本接口

```text
include_once weapons/sam/large_sam_launch_computer.txt

script bool SAM_LaunchComputer(WsfTrack aTrack, WsfPlatform aAssignee, 
                               string aEnvelopeName, double aLaunchDelay)
   extern bool Large_SAM_LaunchComputer(WsfTrack, WsfPlatform, string, double);

   bool canIntercept = false;
   string subType = aAssignee.Type();
   if ((subType == "LARGE_SAM_BATTALION") ||
       (subType == "LARGE_SAM_LAUNCHER"))
   {
      canIntercept = Large_SAM_LaunchComputer(aTrack, aAssignee, aEnvelopeName, aLaunchDelay);
   }

   return canIntercept;
end_script
```

---

## 来源: swdev/src/cv/weapons.txt (weapon)

### 代码片段 9 - HQ-9B 地空导弹

```text
infrared_signature HQ_9B_INFRARED_SIGNATURE
   constant 1 watts/steradian
end_infrared_signature

optical_signature HQ_9B_OPTICAL_SIGNATURE
   constant 1 m^2
end_optical_signature

radar_signature HQ_9B_RADAR_SIGNATURE
   constant 1 m^2
end_radar_signature

platform_type HQ_9B_MISSILE WSF_PLATFORM
   icon SA-10_Missile
   category Missile9B
   
   infrared_signature HQ_9B_INFRARED_SIGNATURE
   optical_signature  HQ_9B_OPTICAL_SIGNATURE
   radar_signature    HQ_9B_RADAR_SIGNATURE
   
   mover WSF_STRAIGHT_LINE_MOVER
      tof_and_speed
         0.0 s       100 m/s
         10.0 s     1400 m/s
      end_tof_and_speed
      maximum_lateral_acceleration  28 g
      guidance_mode                 lead_pursuit
   end_mover
   
   processor fuse WSF_AIR_TARGET_FUSE
      gross_proximity_range   1000 m
      fine_update_interval    0.05 s
   end_processor
   
   processor seeker WSF_PERFECT_TRACKER
      update_interval 0.5 s
   end_processor
end_platform_type

weapon_effects HQ_9B_MISSILE_EFFECT WSF_GRADUATED_LETHALITY
   radius_and_pk 1000 m 0.8
   radius_and_pk 2000 m 0.5
end_weapon_effects

weapon HQ_9B_MISSILE WSF_EXPLICIT_WEAPON
   category Missile
   launched_platform_type HQ_9B_MISSILE
   weapon_effects HQ_9B_MISSILE_EFFECT
   tilt 89.9 deg
   quantity                 4
   firing_delay             0.5 sec
   salvo_interval           5.0 sec
   slew_mode                azimuth_and_elevation
   azimuth_slew_limits      -180.0 deg 180.0 deg
   elevation_slew_limits    10.0 deg 70.0 deg
end_weapon
```

### 代码片段 10 - HQ-10 近程防空导弹

```text
infrared_signature HQ_10_INFRARED_SIGNATURE
   constant 1 watts/steradian
end_infrared_signature

optical_signature HQ_10_OPTICAL_SIGNATURE
   constant 1 m^2
end_optical_signature

radar_signature HQ_10_RADAR_SIGNATURE
   constant 1 m^2
end_radar_signature

platform_type HQ_10_MISSILE WSF_PLATFORM
   icon SA-10_Missile
   category MissileH10
   
   mover WSF_STRAIGHT_LINE_MOVER
      tof_and_speed
         0.0 s       100 m/s
         10.0 s     1000 m/s
      end_tof_and_speed
      maximum_lateral_acceleration  28 g
      guidance_mode                 lead_pursuit
   end_mover
   
   processor fuse WSF_AIR_TARGET_FUSE
      gross_proximity_range   1000 m
      fine_update_interval    0.05 s
   end_processor
   
   processor seeker WSF_PERFECT_TRACKER
      update_interval 0.5 s
   end_processor
end_platform_type

weapon_effects HQ_10_MISSILE_EFFECT WSF_GRADUATED_LETHALITY
   radius_and_pk 100 m 1.0
end_weapon_effects

weapon HQ_10_MISSILE WSF_EXPLICIT_WEAPON
   category Missile
   launched_platform_type HQ_10_MISSILE
   weapon_effects HQ_10_MISSILE_EFFECT
   tilt 89.9 deg
   quantity                 24
   firing_delay             0.5 sec
   salvo_interval           5.0 sec
   slew_mode                azimuth_and_elevation
   azimuth_slew_limits      -180.0 deg 180.0 deg
   elevation_slew_limits    10.0 deg 70.0 deg
end_weapon
```

### 代码片段 11 - YJ-18C 反舰导弹

```text
antenna_pattern YJ_18C_ANTENNA
  sine_pattern
     peak_gain            31 db
     minimum_gain         -10 db
     azimuth_beamwidth    4.6 deg
     elevation_beamwidth  4.6 deg
  end_sine_pattern
end_antenna_pattern

aero YJ_18C_AERO WSF_AERO
end_aero

platform_type YJ_18C WSF_PLATFORM
   icon Missile
   category MissileYJ18
   mover WSF_GUIDED_MOVER
      stage 1
         total_mass 1400.0 lbm
         fuel_mass 900.0 lbm
         thrust_duration 20 sec
         thrust 9000 lbf
         aero YJ_18C_AERO
      end_stage
      
      stage 2
         total_mass 1600.0 lbm
         fuel_mass 1000.0 lbm
         thrust_duration 3.3 sec
         thrust 9000 lbf
         aero YJ_18C_AERO
      end_stage
      
   end_mover
   
   processor seeker WSF_PERFECT_TRACKER
      update_interval 0.5 sec
   end_processor
   
   processor computer WSF_GUIDANCE_COMPUTER
      update_interval 0.1 sec
      proportional_navigation_gain 8.0
      guidance_delay 2 sec
      maximum_commanded_g 6.0 g
   end_processor
   
   processor fuse WSF_GROUND_TARGET_FUSE
   end_processor
end_platform_type

weapon_effects YJ_18C_EFFECT WSF_GRADUATED_LETHALITY
   radius_and_pk 20.0 m 0.01
end_weapon_effects

weapon YJ_18C WSF_EXPLICIT_WEAPON
   category Missile
   launched_platform_type YJ_18C
   weapon_effects YJ_18C_EFFECT
   quantity 1
   firing_delay 0.0 sec
   salvo_interval 2.0 sec
   slew_mode azimuth
   azimuth_slew_limits -180.0 deg 180.0 deg
   tilt 89.9 deg
   launch_delta_v 60.0 0.0 0.0 fps
end_weapon
```

### 代码片段 12 - SM-2 舰空导弹

```text
platform_type SM_2_MISSILE WSF_PLATFORM
   icon SA-10_Missile
   category Missile
   
   mover WSF_STRAIGHT_LINE_MOVER
      tof_and_speed
         0.0 s       100 m/s
         10.0 s      300 m/s
      end_tof_and_speed
      maximum_lateral_acceleration  1 g
      guidance_mode                 lead_pursuit
   end_mover
   
   processor fuse WSF_AIR_TARGET_FUSE
      gross_proximity_range   1000 m
      fine_update_interval    0.05 s
   end_processor
   
   processor seeker WSF_PERFECT_TRACKER
      update_interval 60 s
   end_processor
end_platform_type

weapon_effects SM_2_MISSILE_EFFECT WSF_GRADUATED_LETHALITY
   radius_and_pk 1000 m 0.01
end_weapon_effects

weapon SM_2_MISSILE WSF_EXPLICIT_WEAPON
   launched_platform_type SM_2_MISSILE
   weapon_effects SM_2_MISSILE_EFFECT
   tilt 89.9 deg
   quantity                 24
   firing_delay             0.5 sec
   salvo_interval           5.0 sec
   slew_mode                azimuth_and_elevation
   azimuth_slew_limits      -180.0 deg 180.0 deg
   elevation_slew_limits    10.0 deg 70.0 deg
end_weapon
```