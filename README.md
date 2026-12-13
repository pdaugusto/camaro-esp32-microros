# camaro-esp32-microros

![PlatformIO](https://img.shields.io/badge/PlatformIO-6.x-orange?style=for-the-badge&logo=platformio)
![ESP32](https://img.shields.io/badge/ESP32-DevKit-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![ROS 2](https://img.shields.io/badge/micro--ROS-Jazzy-22314C?style=for-the-badge&logo=ros&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)

ESP32 firmware that turns **two H-bridges into a ROS 2 Ackermann vehicle**. It subscribes `/cmd_vel` over micro-ROS (USB serial), computes the steering angle with the bicycle model (`atan(w·L/|v|)`) and drives the traction motor + steering piston at 20 kHz PWM — with a dead-man safety stop.

<p align="center">
  <img src="docs/esp32_no_camaro.jpg" alt="The ESP32 and H-bridges aboard the Smart Camaro" width="420">
</p>
<p align="center"><sub>The ESP32 in the delivery basket of the Smart Camaro — the robot this drives</sub></p>

> Firmware of the **Smart Camaro** autonomous delivery robot ([GIPAR/IFBA](https://github.com/GIPAR)), Phase 1: teleoperated, open loop. Based on the NARA wheelchair firmware (hence GPL-3.0).

## How it works

```
/cmd_vel (Twist) ──► ESP32 micro-ROS ──► traction: v → PWM% (capped)
                                   └──► steering: atan(w·WHEELBASE/|v|) → piston H-bridge
```

- **micro-ROS over USB serial** at 921600 baud — waits for the agent to appear, then joins `ROS_DOMAIN_ID 0`
- **50 Hz control loop** (`rclc` timer); QoS `sensor_data`, depth 1 (last command wins)
- **Dead-man switch**: no `/cmd_vel` for 500 ms → everything stops
- **Bicycle-model steering**: the commanded `angular.z` becomes a wheel angle with real geometry (same `WHEELBASE = 0.71` and `MAX_STEER = 0.6` as the URDF and teleop), with deadband and configurable piston power
- **MCPWM at 20 kHz** on both H-bridges — no audible whine, electric brake at zero

## Hardware

| Part | Role |
|---|---|
| ESP32 DevKit (doit) | micro-ROS node `camaro_esp32` |
| 2× HW-039 (BTS7960) H-bridge | traction motor + steering piston |
| 5V USB | bridge logic (VCC, R_EN, L_EN) |

Wiring (all pins in [`include/camaro_config.h`](include/camaro_config.h)):

```
TRACTION: RPWM=D25  LPWM=D26     STEERING: RPWM=D32  LPWM=D33
VIN(5V)  -> VCC, R_EN, L_EN (both bridges)     GND -> GND (both)
```

## Build & flash

```bash
pip install platformio        # if needed
pio run -t upload              # build + flash (board: esp32doit-devkit-v1)
```

Pins, geometry and limits are all `#define`s in `camaro_config.h` — start with `TRACTION_PWM_LIMIT` low and raise it after the first bench test.

## Run with ROS 2

```bash
# terminal 1 — agent (firmware waits for this)
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 921600

# terminal 2 — drive
ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.3}, angular: {z: 0.2}}"
```

Works out of the box with any ROS 2 teleop that publishes `/cmd_vel` — including [ros2-smooth-teleop](https://github.com/pdaugusto/ros2-smooth-teleop).

## Roadmap

Phase 1 (this repo): open-loop teleop — velocity-proportional traction, direction-hold steering piston.
Phase 2: encoders + Hall sensors for closed-loop steering angle (the `ESP32Encoder` and `QuickPID` deps are already declared).

## Related

- [GIPAR/noblecamaro](https://github.com/GIPAR/noblecamaro) — the Smart Camaro project
- [GIPAR/noblenara](https://github.com/GIPAR/noblenara) — the NARA wheelchair (firmware origin, GPL-3.0)
- [pdaugusto/ros2-smooth-teleop](https://github.com/pdaugusto/ros2-smooth-teleop) — GUI teleoperator, the other side of the `/cmd_vel`

## License

[GPL-3.0](LICENSE) — derived from the NARA wheelchair firmware (GIPAR), which is GPL-3.0.
