---
source: demos/sensors.txt
date: 2026-06-10
category: sensor
---

## 来源: demos/sensors.txt (sensor)

文档标题: LRSAM TTR Radar / Generic Seeker / Sensor Configuration

### 代码片段 1 - LRSAM 目标追踪雷达

```text
antenna_pattern LRSAM_TTR_ANTENNA
  sine_pattern
    peak_gain            40 dB
    minimum_gain         -10.0 db
    azimuth_beamwidth    1 deg
    elevation_beamwidth  1 deg
  end_sine_pattern
end_antenna_pattern

sensor LRSAM_TTR WSF_RADAR_SENSOR
   selection_mode                      multiple
   slew_mode                           azimuth_and_elevation
   azimuth_slew_limits                 -180 deg 180 deg
   elevation_slew_limits               0.0 deg 80.0 deg

   mode_template
      maximum_request_count            1
      one_m2_detect_range              150.0 nm
      antenna_height                   4.0 m
      transmitter
         antenna_pattern               LRSAM_TTR_ANTENNA
         power                         1000.0 kw
         frequency                     9500 mhz
         internal_loss                 2 db
      end_transmitter
      receiver
         antenna_pattern               LRSAM_TTR_ANTENNA
         bandwidth                     500.0 khz
         noise_power                   -160 dBw
         internal_loss                 7 dB
      end_receiver
      probability_of_false_alarm       1.0e-6
      required_pd                      0.5
      swerling_case                    1
      reports_range
      reports_bearing
      reports_elevation
      reports_velocity
   end_mode_template

   mode SEARCH
      cue_mode azimuth
      scan_mode                       azimuth_and_elevation
      azimuth_scan_limits            -10 deg 10 deg
      elevation_scan_limits            0 deg 40 deg
      frame_time                       2.0 sec
      hits_to_establish_track          3 5
      hits_to_maintain_track           1 3
      track_quality                    0.7
   end_mode

   mode ACQUIRE
      maximum_request_count            1
      scan_mode                        azimuth_and_elevation
      azimuth_scan_limits              -2 deg 2 deg
      elevation_scan_limits            -2 deg 2 deg
      frame_time                       1.0 sec
      hits_to_establish_track          2 4
      hits_to_maintain_track           1 3
      track_quality                    0.9
   end_mode

   mode TRACK
      maximum_request_count            1
      scan_mode                        azimuth_and_elevation
      azimuth_scan_limits              -1 deg 1 deg
      elevation_scan_limits            -1 deg 1 deg
      frame_time                       1.0 sec
      hits_to_establish_track          2 4
      hits_to_maintain_track           1 3
      track_quality                    1.0
   end_mode

   ignore_same_side
end_sensor
```

### 代码片段 2 - 几何传感器

```text
sensor find WSF_GEOMETRIC_SENSOR
   ignore_same_side
   frame_time 10 sec
   reports_location
   on
   track_quality 0.5
   internal_link tracker
end_sensor
```

### 代码片段 3 - 导弹导引头

```text
sensor missile_seeker SIMPLE_GENERIC_SEEKER
   on
   category       missile_seeker
   internal_link  data_mgr
   internal_link  seeker_activation
end_sensor
```

### 代码片段 4 - 战斗机雷达传感器

```text
sensor FighterSensor SCOUT_RADAR
  on
  internal_link data_mgr
  ignore_same_side
end_sensor
```

---

## 来源: training/sensors.txt (sensor)

### 代码片段 5 - TTR 雷达配置

```text
antenna_pattern TTR_RADAR_ANTENNA
  sine_pattern
    peak_gain            35 dB
    minimum_gain      -10.0 dB
    azimuth_beamwidth    1 deg
    elevation_beamwidth  1 deg
  end_sine_pattern
end_antenna_pattern

sensor TTR_RADAR WSF_RADAR_SENSOR
   selection_mode                 multiple
   slew_mode                      azimuth_and_elevation
   azimuth_slew_limits            -180 deg 180 deg
   elevation_slew_limits          0.0 deg 80.0 deg

   mode_template
      one_m2_detect_range            35.0 nm
      maximum_range                 100.0 nm
      antenna_height                 4.0 m

      transmitter
         antenna_pattern             TTR_RADAR_ANTENNA
         power                       1000.0 kw
         frequency                   9500 mhz
         internal_loss               2 db
      end_transmitter

      receiver
         antenna_pattern             TTR_RADAR_ANTENNA
         bandwidth                   500.0 khz
         noise_power                 -160 dBw
         internal_loss               7 dB
      end_receiver

      probability_of_false_alarm     1.0e-6
      required_pd                    0.5
      swerling_case                  1

      reports_range
      reports_bearing
      reports_elevation
      reports_velocity
   end_mode_template

   mode ACQUIRE
      maximum_request_count          1
      scan_mode                      azimuth_and_elevation
      azimuth_scan_limits            -5 deg 5 deg
      elevation_scan_limits          -5 deg 5 deg
      frame_time                     2.0 sec
      hits_to_establish_track        3 5
      hits_to_maintain_track         1 3
      track_quality                  0.8
   end_mode

   mode TRACK
      maximum_request_count          1
      scan_mode                      azimuth_and_elevation
      azimuth_scan_limits            -1 deg 1 deg
      elevation_scan_limits          -1 deg 1 deg
      frame_time                     1.0 sec
      hits_to_establish_track        3 5
      hits_to_maintain_track         1 3
      track_quality                  1.0
   end_mode
end_sensor
```

### 代码片段 6 - EW 雷达配置

```text
antenna_pattern EW_RADAR_ANTENNA
  rectangular_pattern
    peak_gain              20 dB
    minimum_gain           -10.0 db
    azimuth_beamwidth      10 deg
    elevation_beamwidth    20 deg
  end_rectangular_pattern
end_antenna_pattern

sensor EW_RADAR WSF_RADAR_SENSOR
   one_m2_detect_range            100.0 nm
   maximum_range                  200.0 nm
   antenna_height                 6.0 m
   frame_time                     20.0 sec
   scan_mode                      azimuth
   azimuth_scan_limits            -180 deg 180 deg

   transmitter
      antenna_pattern             EW_RADAR_ANTENNA
      beam_tilt                   10.0 deg
      power                       1000.0 kw
      frequency                   200 mhz
      internal_loss               2 db
   end_transmitter

   receiver
      antenna_pattern             EW_RADAR_ANTENNA
      beam_tilt                   10.0 deg
      bandwidth                   2.0 mhz
      noise_power                 -160 dBw
      internal_loss               7 dB
   end_receiver

   probability_of_false_alarm     1.0e-6
   required_pd                    0.5
   swerling_case                  1

   hits_to_establish_track        3 5
   hits_to_maintain_track         1 3

   track_quality 0.5

   reports_range
   reports_bearing
   reports_iff
end_sensor
```

---

## 来源: swdev/src/cv/sensors.txt (sensor)

### 代码片段 7 - CV 雷达传感器

```text
sensor CV_SENSOR WSF_RADAR_SENSOR
   off
   ignore_same_side
   
   one_m2_detect_range  50 nm
   maximum_range        250 km
   
   antenna_height       5 m
   frame_time           0.1 sec
   
   scan_mode azimuth_and_elevation
   azimuth_scan_limits  -180 deg 180 deg
   elevation_scan_limits 0 deg 90 deg
   
   transmitter
      antenna_pattern   ANTENNA
      power             1000 kw
      frequency         3000 mhz
      internal_loss     2 db
   end_transmitter
   
   receiver
      antenna_pattern   ANTENNA
      bandwidth         2 mhz
      noise_power      -160 dBw
      internal_loss     7 dB
   end_receiver
   
   probability_of_false_alarm    1.0e-6
   required_pd 0.5
   swerling_case 1
   
   hits_to_establish_track    1 1
   hits_to_maintain_track     1 5
   
   track_quality     0.8
   
   reports_range
   reports_bearing
   reports_elevation
   reports_location
   reports_velocity
   reports_range_rate
   reports_iff
   reports_side
   reports_type
   reports_signal_to_noise
   reports_frequency
   reports_other
end_sensor
```

### 代码片段 8 - ARGS-54 导弹导引头

```text
antenna_pattern ARGS-54_ANTENNA
  sine_pattern
     peak_gain            31 db
     minimum_gain         -10 db
     azimuth_beamwidth    4.6 deg
     elevation_beamwidth  4.6 deg
  end_sine_pattern
end_antenna_pattern

sensor ARGS-54 WSF_RADAR_SENSOR
   maximum_request_count          1
   frame_time                     1.0 sec
   one_m2_detect_range            10 km
   maximum_range                  60 km
   
   slew_mode                      azimuth_and_elevation
   azimuth_slew_limits            -45.0 deg 45.0 deg
   elevation_slew_limits          -20.0 deg 10.0 deg
   
   scan_mode                      azimuth_and_elevation
   azimuth_scan_limits            -45.0 deg 45.0 deg
   elevation_scan_limits          -20.0 deg 10.0 deg
   
   transmitter
      antenna_pattern             ARGS-54_ANTENNA
      power                       500 w
      frequency                   9000 mhz
      pulse_width                 1.0 usec
      pulse_repetition_frequency  3600 hz
   end_transmitter
   
   receiver
      antenna_pattern             ARGS-54_ANTENNA
      bandwidth                   1.0 mhz
   end_receiver
   
   hits_to_establish_track  2 2
   hits_to_maintain_track   1 3
   
   track_quality            1.0
   
   ignore_domain land
   ignore_domain air
   ignore_domain subsurface
   ignore_domain space
   
   reports_range
   reports_bearing
   reports_elevation
end_sensor
```