# pwr_v2
Main Power Board (2nd version) PCB files.

This board was designed for SeeGoals, a project under FIA Robotics at Linkoping University, Sweden. I designed the complete PCB, and the design files are shared here with permission from LiU SeeGoals.

This is the main power distribution and interface board for the robot, powered by a 23.8V LiPo battery. This board is designed with KiCAD 8, and this repository contains the KiCAD project files and related documents.

# Documentations
📄 [Schematic PDF](Docs%20and%20Images/pwr_v2_schematic.pdf)
📄 [Layout PDF ](Docs%20and%20Images/pwr_v2_CopperLayers.pdf)

# 3D renders
Top view
![Top Layer](Docs%20and%20Images/3dRenders/pwr_v2_3dT.png)
Bottom view
![Bottom Layer](Docs%20and%20Images/3dRenders/pwr_v2_3dB.png)


Main features:
- 3.3V, 5V and 12V buck converters
- IMU on board
- Main power switch
- Dribbler motor controller 
- Interfaces for STM32 Nucleo, nRF board, motor drivers, kicker board, IR board and dribbler motor.

Stackup: 
- 4-layer FR4 PCB with 1.6mm thickness
- Copper thickness: 1 oz outer layer and 0.5 oz inner layers.

Design considerations:
- High-current power distribution from the LiPo battery.
- Dedicated power and signal layers.
- 4-layered stackup for improved grounding and power integrity.
- Decoupling capacitors placed carefully near the components.
- Modular interface for sub-system integration.

Validation	
- This board was fabricated, assembled and integrated into the robot.
- All designed features were functionally validated and operate as expected.

This is the second version of the board, featuring updated connectors, motor drivers moved to a dedicated board, an added power switch, and Nucleo connectors changed from SMD to THT.
