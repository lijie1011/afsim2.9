---
source: demos/processors.txt
date: 2026-06-10
category: processor
---

## 来源: demos/processors.txt (processor)

文档标题: Task Processor / Track Processor / Guidance Computer / Filter

### 代码片段 1 - 任务处理器状态机 (雷达追踪)

```text
processor operator WSF_TASK_PROCESSOR
   show_state_transitions

   evaluation_interval DETECTED 0.5 sec
   state DETECTED
      next_state TRY_TO_ACQUIRE
         return StartTracking(TRACK, "DUMMY", PLATFORM.Sensor("ttr"), "SEARCH");
      end_next_state
   end_state

   evaluation_interval TRY_TO_ACQUIRE 0.5 sec
   state TRY_TO_ACQUIRE
      next_state TRY_TO_TRACK
         bool status = false;
         if (TRACK.TrackQuality() > 0.65)
         {
            status = StartTracking(TRACK, "DUMMY", PLATFORM.Sensor("ttr"), "ACQUIRE");
         }
         return status;
      end_next_state
   end_state

   evaluation_interval TRY_TO_TRACK 0.5 sec
   state TRY_TO_TRACK
      next_state TRY_TO_FIRE
         bool status = false;
         if (TRACK.TrackQuality() > 0.85)
         {
            status = StartTracking(TRACK, "DUMMY", PLATFORM.Sensor("ttr"), "TRACK");
         }
         return status;
      end_next_state
   end_state

   evaluation_interval TRY_TO_FIRE 0.5 sec
   state TRY_TO_FIRE
      next_state FIRED
         bool status = false;
         if (TRACK.TrackQuality() > 0.95)
         {
            WsfPlatform launcher = WsfSimulation.FindPlatform("launcher");
            status = FireAt(TRACK, "DUMMY", "lrsam", 1, launcher);
         }
         return status;
      end_next_state
   end_state

   evaluation_interval FIRED 0.1 sec
   state FIRED
      next_state FIRED
         return true;
      end_next_state
   end_state
end_processor
```

### 代码片段 2 - 六自由度制导计算机

```text
processor guidance WSF_SIX_DOF_GUIDANCE_COMPUTER
   update_interval 0.01 sec

   phase LAUNCH_GUIDANCE
      time_constant                   0.1 sec
      proportional_navigation_gain    0
      velocity_pursuit_gain           0
      g_bias                          0
      next_phase MIDCOURSE when phase_time > 3 sec
   end_phase

   phase MIDCOURSE
      time_constant                   0.01 sec
      proportional_navigation_gain    5
      velocity_pursuit_gain           6
      g_bias                          2
      next_phase TERMINAL_GUIDANCE when range_to_intercept < 2 nm
   end_phase

   phase TERMINAL_GUIDANCE
      time_constant                   0 sec
      proportional_navigation_gain    6
      velocity_pursuit_gain           10
      g_bias                          3
   end_phase
end_processor
```

### 代码片段 3 - 目标追踪处理器

```text
processor data_mgr WSF_TRACK_PROCESSOR
   on
   master_track_processor
   update_interval 0.01 sec
   purge_interval  1 sec
end_processor
```

### 代码片段 4 - 空对空引信处理器

```text
processor fuse WSF_AIR_TARGET_FUSE
   use_current_target
   update_interval           0.1 sec
   fine_update_interval      0.05 sec
   gross_proximity_range     500 ft
   detonate_below_height_agl 20.0 ft
   detonate_below_height_msl 20.0 ft
   maximum_time_of_flight    600.0 sec
end_processor
```

### 代码片段 5 - 卡尔曼滤波器

```text
filter FILTER_TACTICS WSF_KALMAN_FILTER
   range_measurement_sigma       50. m
   bearing_measurement_sigma     0.1 deg
   elevation_measurement_sigma   0.1 deg
   process_noise_sigmas_XYZ  50 50 30
end_filter
```

### 代码片段 6 - 行为树处理器

```text
edit processor task_mgr
   advanced_behavior_tree
      btt on
      parallel
         behavior_node choose_tree
         sequence
            condition run_engage
            parallel
               selector
                  behavior_node pursue_weapon_task_target
                  behavior_node planned_route
               end_selector
               behavior_node engage_weapon_task_target
            end_parallel
         end_sequence
         sequence
            condition run_checkpoints
            sequence
               behavior_node fly_checkpoint_1
               behavior_node fly_checkpoint_2
               behavior_node fly_checkpoint_3
            end_sequence
         end_sequence
         sequence
            condition run_rtb
            behavior_node rtb
         end_sequence
      end_parallel
   end_advanced_behavior_tree
end_processor
```

---

## 来源: training/processors.txt (processor)

### 代码片段 7 - IADS 指挥官数据管理器

```text
processor IADS_CMDR_DATA_MGR WSF_TRACK_PROCESSOR
   purge_interval       60 sec
end_processor
```

### 代码片段 8 - IADS 指挥官任务管理器

```text
processor IADS_CMDR_TASK_MGR WSF_TASK_PROCESSOR
   number_of_servers            5
   track_update_interval        10.0 sec

   script_variables
      int MAX_SAMS_PER_TARGET     = 2;
      int MAX_ASSIGNMENTS_PER_SAM = 4;
      string WEAPON_NAME          = "sam";
      bool REQUIRE_ASSIGNMENT     = false;
   end_script_variables

   script bool IsAssignable()
      if (REQUIRE_ASSIGNMENT == true &&
          TasksReceivedFor(TRACK.TrackId()) <= 0)
      {
         return false;
      }
      if ((! TRACK.IFF_Friend()) &&
          (TRACK.TimeSinceUpdated() < 30.0))
      {
         return true;
      }
      return false;
   end_script

   script bool WeaponsAvailable(WsfPlatform aAssignee)
      bool weaponsAvailable = false;
      int quantity = 0;
      WsfWeapon weapon = aAssignee.Weapon(WEAPON_NAME);
      if (weapon.IsTurnedOn())
      {
         quantity = quantity + weapon.QuantityRemaining();
      }
      if (quantity > 0)
      {
         weaponsAvailable = true;
      }
      else
      {
         foreach (WsfPlatform sub in aAssignee.Subordinates())
         {
            weapon = sub.Weapon(WEAPON_NAME);
            if (weapon.IsTurnedOn())
            {
               quantity = quantity + weapon.QuantityRemaining();
            }
         }
         if (quantity > 0) weaponsAvailable = true;
      }
      return weaponsAvailable;
   end_script

   script void MakeAssignments()
      Array<WsfPlatform> filter = Array<WsfPlatform>();
      foreach (WsfPlatform sub in PLATFORM.Subordinates())
      {
         if (sub.Type() == "LARGE_SAM_BATTALION")
         {
            if (WeaponsAvailable(sub) &&
                (TasksAssignedTo(sub) < MAX_ASSIGNMENTS_PER_SAM) &&
                (TasksAssignedTo(sub, TRACK.TrackId()) < 1) &&
                (TRACK.WithinZoneOf(sub, "battalion_sector")))
            {
               writeln_d("*** Adding ", sub.Name(), " to filter");
               filter.PushBack(sub);
            }
         }
      }
      int numAssignments = (int)MATH.Min(filter.Size(), MAX_SAMS_PER_TARGET);
      for (int i=0; i < numAssignments; i = i + 1)
      {
         AssignTask(TRACK, "ENGAGE", filter[i]);
      }
   end_script

   evaluation_interval DETECTED 10.0 sec
   state DETECTED
      next_state ASSIGNED
         if (! IsAssignable()) return false;
         MakeAssignments();
         return true;
      end_next_state
   end_state

   evaluation_interval ASSIGNED 10.0 sec
   state ASSIGNED
      next_state DETECTED
         if (! IsAssignable())
         {
            CancelTask(TRACK.TrackId());
            return true;
         }
         MakeAssignments();
         return false;
      end_next_state
   end_state
end_processor
```

### 代码片段 9 - SAM 营级任务管理器

```text
processor LARGE_SAM_BATTALION_TASK_MGR BLUE_SAM_BATTERY_TASK_MGR
   number_of_servers            2

   on_initialize
      SENSOR_NAME             = "ttr";
      REQUIRED_TRACK_QUALITY  = 0.75;
      SENSOR_ACQUIRE_MODE     = "ACQUIRE";
      SENSOR_TRACK_MODE       = "TRACK";
      WEAPON_NAME             = "sam";
      ENVELOPE                = "full_kinematic";
      SALVO_SIZE              = 2;
   end_on_initialize

   script void EvaluateOperatingLevel()
      if ((TasksReceived() > 0) ||
          (OperatingLevelFor("ENGAGE") > 0))
      {
         foreach (WsfPlatform sub in PLATFORM.Subordinates())
         {
            string subType = sub.Type();
            if (subType == "ACQ_RADAR")
            {
               if (OperatingLevelFor("ENGAGE", sub) < 1)
               {
                  ChangeOperatingLevel("ENGAGE", 1, sub);
                  break;
               }
            }
         }
      }
      else
      {
         foreach (WsfPlatform sub in PLATFORM.Subordinates())
         {
            string subType = sub.Type();
            if (subType == "ACQ_RADAR")
            {
               if (OperatingLevelFor("ENGAGE", sub) > 0)
               {
                  ChangeOperatingLevel("ENGAGE", 0, sub);
                  break;
               }
            }
         }
      }
   end_script

   script void on_task_assign(WsfTask aTask, WsfTrack aTrack)
      EvaluateOperatingLevel();
   end_script

   script void on_task_cancel(WsfTask aTask)
      EvaluateOperatingLevel();
   end_script

end_processor
```

### 代码片段 10 - 行为树脚本处理器

```text
add processor tree WSF_SCRIPT_PROCESSOR
   update_interval 50 sec
   on_update writeln(""); end_on_update
   behavior_tree
      sequence
         selector
            sequence
               behavior_node a
               behavior_node b
            end_sequence
            behavior_node c
         end_selector
         selector
            behavior_node d
            behavior_node e
         end_selector
         sequence
            behavior_node f
            selector
               behavior_node g
               behavior_node h
            end_selector
         end_sequence
      end_sequence
   end_behavior_tree
end_processor
```

---

## 来源: training/fire_control.txt (processor)

### 代码片段 11 - SAM 发射计算机脚本

```text
script bool Large_SAM_LaunchComputer(WsfTrack aTrack,
                                     WsfPlatform aLauncher,
                                     string aEnvelopeName,
                                     double aLaunchDelay)

   bool canIntercept = false;

   double tgtAlt = aLauncher.RelativeAltitudeOf(aTrack);

   double maxTOF = 0.0;
   double avgSpd = 0.0;
   double maxRng = 0.0;
   double shootDelay = 0.0;

   maxRng = 25.0 * 1852.0;   // 25 nautical miles
   maxTOF = 27.0;
   avgSpd = 2643.0 * 1852.0 / 3600.0; // kts -> m/sec

   WsfWaypoint intercept = WsfWaypoint();
   double tti = aLauncher.InterceptLocation2D(aTrack, intercept, avgSpd, aLaunchDelay + shootDelay);
   if ((tti > 0.0) && (tti < maxTOF))
   {
      double lat = intercept.Latitude();
      double lon = intercept.Longitude();
      WsfGeoPoint point;
      point = point.Construct(lat, lon, tgtAlt);
      canIntercept = point.WithinZoneOf(aLauncher, aEnvelopeName);
   }

   return canIntercept;
end_script
```

### 代码片段 12 - 武器定义数据结构

```text
script_struct WeaponData
   script_variables
      string type = "";
      double rangeMin = 0;
      double rangeMax = 0;
      bool onlyUseInRange = true;
      double averageSpeed = 0;
      double maxTimeFlight = 0;
      int numActiveMax = 0;
      bool domainAir = false;
      bool domainLand = false;
      double maxFiringAngle = 0;
   end_script_variables
end_script_struct

script_variables
   Map<string, struct> gWeaponDefs = Map<string, struct>();
   
   gWeaponDefs["MEDIUM_RANGE_MISSILE"] = struct.New("WeaponData");
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->type           = "MEDIUM_RANGE_MISSILE";
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->rangeMin       = 50;
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->rangeMax       = 111120;   // ~60 nm
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->averageSpeed   = 1657.283; // mach 5 (m/s)
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->maxTimeFlight  = 67.05;
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->numActiveMax   = 2;
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->domainAir      = true;
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->domainLand     = false;
   gWeaponDefs["MEDIUM_RANGE_MISSILE"]->maxFiringAngle = 45.0;
   
end_script_variables

script struct GetWeaponData(string aType)
   if (gWeaponDefs.Exists(aType))
   {
      return gWeaponDefs.Get(aType);
   }
   else
   {
      return struct.New("WeaponData");
   }
end_script
```

### 代码片段 13 - 武器可用性检查

```text
script bool WeaponCapableAvailableAgainstThreat(WsfWeapon weapon, WsfTrack track)
   if (weapon.IsNull() || !weapon.IsValid() || track.IsNull() || !track.IsValid())
   {
      return false;
   }
   if ((weapon.QuantityRemaining()-weapon.WeaponsPendingFor(WsfTrackId())) <= 0)
   {
      return false;
   }
   
   struct weaponData = GetWeaponData(weapon.Type());
   if (weaponData->type == weapon.Type())
   {
      if ((track.AirDomain()  && !weaponData->domainAir) ||
          (track.LandDomain() && !weaponData->domainLand))
      {
         return false;
      }
   }
   else
   {
      WsfLaunchComputer lcPtr = weapon.LaunchComputer();
      if (lcPtr.IsValid())
      {
         if (track.AirDomain() && lcPtr.IsA_TypeOf("WSF_AIR_TO_AIR_LAUNCH_COMPUTER"))
         {
            return true;
         }
         else if (track.LandDomain() && lcPtr.IsA_TypeOf("WSF_ATG_LAUNCH_COMPUTER"))
         {
            return true;
         }
      }
      return false;
   }
   return true;
end_script
```

### 代码片段 14 - 开火范围检查

```text
script bool InRangeToFire(WsfPlatform shooter, WsfWeapon weapon, WsfTrack track, 
                          double percentRangeMax, double percentRangeMin)

   WsfLaunchComputer lcPtr = weapon.LaunchComputer();

   if (lcPtr.IsValid() && lcPtr.IsA_TypeOf("WSF_AIR_TO_AIR_LAUNCH_COMPUTER"))
   {
      Array<double> returnedValues = lcPtr.LookupResult(track);

      double theRmax    = returnedValues[0];
      double theRmaxTOF = returnedValues[1];
      double theRne     = returnedValues[2];
      double theRneTOF  = returnedValues[3];
      double theRmin    = returnedValues[4];
      double theRminTOF = returnedValues[5];
      double range      = track.GroundRangeTo(shooter);

      if (range < 5000)
      {
         if (theRmin == -1.0) return false;
         double RminConstraint = theRmin * percentRangeMin;
         if (range < RminConstraint) return false;
      }

      if (range < theRne)
      {
         return true;
      }

      if (theRmax == -1.0) return false;
      if (range > (theRmax * percentRangeMax)) return false;

   }
   else if (lcPtr.IsValid() && lcPtr.IsA_TypeOf("WSF_ATG_LAUNCH_COMPUTER"))
   {
      if (!lcPtr.CanIntercept(track)) return false;
   }
   else
   {
      struct weaponData = GetWeaponData(weapon.Type());
      double effectiveRange     = EffectiveRange(shooter, track);
      double absRelativeBearing = MATH.Fabs(shooter.RelativeBearingTo(track));

      if ((weaponData->rangeMin * percentRangeMin) > effectiveRange) return false;
      if (absRelativeBearing > weaponData->maxFiringAngle) return false;
      if (weaponData->rangeMax * percentRangeMax < effectiveRange) return false;
   }
   return true;
end_script
```

---

## 来源: swdev/src/cv/processors.txt (processor)

### 代码片段 15 - 自动航母控制处理器

```text
processor AUTO_CV_CONTROL WSF_SCRIPT_PROCESSOR
   script void setCommander()
      PLATFORM.SetCommander(PLATFORM);
   end_script
   
   update_interval 1 s
   on_update
      if(PLATFORM.AuxDataBool("isStart")){
         if(!PLATFORM.AuxDataBool("isSetChain")){
            setCommander();
            PLATFORM.SetAuxData("isSetChain",true);
         }
      }
   end_on_update
end_processor
```

### 代码片段 16 - 自动驱逐舰控制处理器

```text
processor AUTO_DD_CONTROL WSF_SCRIPT_PROCESSOR
   script bool setCommander()
      WsfPlatform commander = WsfSimulation.FindPlatform(PLATFORM.AuxDataString("commanderName"));
      if(commander.IsValid()){
         PLATFORM.SetCommander(commander);
         return true;
      }else{
         writeln("The target commander does not exist.");
         return false;
      }
   end_script
   
   update_interval 1 s
   on_update
      if(PLATFORM.AuxDataBool("isStart")){
         if(!PLATFORM.AuxDataBool("isSetChain")){
            if(setCommander())
               PLATFORM.SetAuxData("isSetChain",true);
         }
      }
   end_on_update
end_processor
```

### 代码片段 17 - 数据管理处理器

```text
processor 055_DATA_MGR WSF_TRACK_PROCESSOR
   purge_interval            60 sec
end_processor
```

### 代码片段 18 - 航母数据管理处理器

```text
processor H16_DATA_MGR WSF_TRACK_PROCESSOR
   purge_interval            60 sec
end_processor
```

### 代码片段 19 - 航母任务管理处理器

```text
processor H16_TASK_MGR NAVAL_SAM_TACTICS
   on_initialize
      USE_ILLUMINATOR   = true;
      ILLUMINATOR_TYPE  = "FRONT_DOME";
      ILLUMINATOR_MODE  = "default";
      WEAPON_NAME       = "sam";
      ENVELOPE          = "half_kinematic";
   end_on_initialize
end_processor
```

### 代码片段 20 - 导弹制导计算机

```text
processor computer WSF_GUIDANCE_COMPUTER
   update_interval 0.1 sec
   proportional_navigation_gain 8.0
   guidance_delay 2 sec
   maximum_commanded_g 6.0 g
end_processor
```