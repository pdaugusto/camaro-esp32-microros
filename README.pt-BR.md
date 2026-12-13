# camaro-esp32-microros (PT-BR)

![PlatformIO](https://img.shields.io/badge/PlatformIO-6.x-orange?style=for-the-badge&logo=platformio)
![ESP32](https://img.shields.io/badge/ESP32-DevKit-E7352C?style=for-the-badge&logo=espressif&logoColor=white)
![ROS 2](https://img.shields.io/badge/micro--ROS-Jazzy-22314C?style=for-the-badge&logo=ros&logoColor=white)
![License](https://img.shields.io/badge/License-GPL--3.0-blue?style=for-the-badge)

Firmware ESP32 que transforma **duas pontes H num veículo Ackermann de ROS 2**. Assina o `/cmd_vel` via micro-ROS (serial USB), calcula o ângulo de direção pelo modelo de bicicleta (`atan(w·L/|v|)`) e aciona o motor de tração + pistão de direção em PWM de 20 kHz — com parada de segurança dead-man.

<p align="center">
  <img src="docs/esp32_no_camaro.jpg" alt="O ESP32 e as pontes H a bordo do Smart Camaro" width="420">
</p>
<p align="center"><sub>O ESP32 no cesto de entregas do Smart Camaro — o robô que este firmware dirige</sub></p>

> Firmware do **Smart Camaro**, robô de entregas autônomo ([GIPAR/IFBA](https://github.com/GIPAR)), Fase 1: teleoperado, malha aberta. Baseado no firmware da cadeira de rodas NARA (por isso GPL-3.0).

## Como funciona

```
/cmd_vel (Twist) ──► ESP32 micro-ROS ──► tração: v → PWM% (com teto)
                                   └──► direção: atan(w·WHEELBASE/|v|) → ponte H do pistão
```

- **micro-ROS via serial USB** a 921600 baud — espera o agent aparecer e entra no `ROS_DOMAIN_ID 0`
- **Malha de controle a 50 Hz** (timer `rclc`); QoS `sensor_data`, depth 1 (último comando vence)
- **Dead-man switch**: sem `/cmd_vel` por 500 ms → para tudo
- **Direção pelo modelo de bicicleta**: o `angular.z` comandado vira ângulo de roda com geometria real (mesmo `WHEELBASE = 0.71` e `MAX_STEER = 0.6` do URDF e do teleop), com deadband e força do pistão configurável
- **MCPWM a 20 kHz** nas duas pontes H — sem chiado audível, freio elétrico no zero

## Hardware

| Peça | Papel |
|---|---|
| ESP32 DevKit (doit) | nó micro-ROS `camaro_esp32` |
| 2× ponte H HW-039 (BTS7960) | motor de tração + pistão de direção |
| 5V da USB | lógica das pontes (VCC, R_EN, L_EN) |

Ligação (todos os pinos em [`include/camaro_config.h`](include/camaro_config.h)):

```
TRAÇÃO:  RPWM=D25  LPWM=D26     DIREÇÃO: RPWM=D32  LPWM=D33
VIN(5V) -> VCC, R_EN, L_EN (duas pontes)     GND -> GND (duas)
```

## Compilar & gravar

```bash
pip install platformio        # se precisar
pio run -t upload              # build + gravação (placa: esp32doit-devkit-v1)
```

Pinos, geometria e limites são `#define`s no `camaro_config.h` — comece com `TRACTION_PWM_LIMIT` baixo e suba depois do primeiro teste na bancada.

## Rodar com ROS 2

```bash
# terminal 1 — agent (o firmware espera por ele)
ros2 run micro_ros_agent micro_ros_agent serial --dev /dev/ttyUSB0 -b 921600

# terminal 2 — dirigir
ros2 topic pub --rate 10 /cmd_vel geometry_msgs/msg/Twist "{linear: {x: 0.3}, angular: {z: 0.2}}"
```

Funciona de cara com qualquer teleop ROS 2 que publique `/cmd_vel` — incluindo o [ros2-smooth-teleop](https://github.com/pdaugusto/ros2-smooth-teleop).

## Fases

Fase 1 (este repo): teleop em malha aberta — tração proporcional à velocidade, pistão de direção segurando o lado.
Fase 2: encoders + sensores Hall para a direção seguir o ângulo em malha fechada (as deps `ESP32Encoder` e `QuickPID` já estão declaradas).

## Licença

[GPL-3.0](LICENSE) — derivado do firmware da NARA (GIPAR), que é GPL-3.0.
