# Flyer-40-lr
A custom-designed 4-inch true-X fpv frame and flight-controller design anyone can copy.


![License](https://img.shields.io/badge/License-CC_BY_NC_4.0-red)
![Betaflight](https://img.shields.io/badge/Betaflight-Compatable-green)
![pcb](https://img.shields.io/badge/FC_H743-v1.0-blue)
![Size](https://img.shields.io/badge/4inch-3~8S-cyan)

# Drome Frame
<img width="1301" height="811" alt="Screenshot 2026-11-06 205613-Photoroom" src="https://github.com/user-attachments/assets/2c1a468b-f090-4719-890a-eb74bd01fa6c" />

## [Onshape Source Link](https://cad.onshape.com/documents/7767b299826ee28d6d3bc6e0/w/ce6efcca4145f2af4c77c21c/e/e4eb970760f7e7a3b4f4810b?renderMode=0&uiState=6b117f2cd63886dd8df93f52)

# Flight Controller
<img width="2400" height="1799" alt="H743 FC Wiring diagram (6)-Photoroom" src="https://github.com/user-attachments/assets/81ae7666-0914-4d6c-807b-c75680ca0992" />


⚠️ Disclaimer
The use and operation of this drone may require regulatory licenses or permits in certain countries. This project is experimental and is provided "as is," without any guarantee of safety or reliability. And it's licensed under the [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](LICENSE) license. You may copy, modify, and build this hardware for personal or educational use, **but commercial manufacturing or selling without prior authorization is strictly prohibited.**

USE AT YOUR OWN RISK.


# Frame Specifications

Frame Size: 4-inch.

Frame type: True-X

Frame wheelbase: 180mm

Recommended motor: 1804 – 3500KV(4s) / 2400KV(6s)

Propeller: Gemfan 4024 bi-blade.

Battery Support: 3S – 8S LiPo.

Suggested battery: (900-2000)mah 4s lipo/ 21700 4s pack(Linkdata 65p)


# Addressable LED for each Arm

<img width="3404" height="1992" alt="Arm led" src="https://github.com/user-attachments/assets/d56c78b4-0b91-47ad-a862-8f4676a3e863" />

LED Size: 2020 ARGB (2mm*2mm)

Oparating voltage: 3.3v-5V (Max 7v)

total led: 2*8, 16 LEDs each

dimension: 35mm * 7mm (L x H)

# Flight Controller Schematics
<img width="1169" height="829" alt="Schematic_flight-controller-std_2026-12-03" src="https://github.com/user-attachments/assets/f55add05-361e-4fcc-a770-3c17f4161e2d" />


# Flight controller Specifications

Flight Controller: Custom-designed STM32H743 FC.

Firmware: Betaflight.

RC Protocol: ELRS, CSRF, frSky (anything that Betaflight supports)

Ports: 10xUART, 2xI2C, 1xSBUS, 1XUSB

Navigation: GPS supported.

gps compatibility: any 15*15mm gps (m10 mini suggested)

Use Case: Long-range FPV, exploration, and experimental flight testing.


# Flight Controller Wiring Diagram
<img width="5747" height="4310" alt="H743 FC Wiring diagram" src="https://github.com/user-attachments/assets/8a14ec1d-0060-4a98-b88f-0f8b4f209880" />
