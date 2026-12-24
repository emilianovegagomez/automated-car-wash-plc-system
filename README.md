
# Automated Car Wash PLC System

## Project Overview

An automated car wash control system developed using Allen-Bradley Studio 5000 Logix Designer and Ladder Logic programming.

The system manages three wash packages (Basic, Super, and Premium), vehicle queuing, timed wash sequences, motor control, digital I/O, and maintenance alerts.

## System Overview

![System Overview](Images/System_Overview.png)

## Key Features

- Three selectable car wash packages
- FIFO-based vehicle queue management
- Sequential process control
- Retentive and non-retentive timers
- Motor and solenoid control
- Digital input and output mapping
- Emergency stop, pause, and cycle stop logic
- Maintenance alerts and status indicators
- Wash counters and revenue calculations

## PLC Program Architecture

| Routine | Function |
|---|---|
| MainRoutine | Subroutine execution |
| R1_System_On_Off | System operation and stop controls |
| R2_Wash_Select_Start | Wash selection and FIFO management |
| R3_Sequence | Automated wash sequence |
| R4_Outputs | Motor, solenoid, and indicator control |
| R5_Alarms | Maintenance and alarm logic |

## Software and Technologies

- Studio 5000 Logix Designer
- Allen-Bradley Compact GuardLogix 5380
- PLC Ladder Logic
- Microsoft Visio
- Industrial Automation
- Sequential Control
- Digital I/O

## Project Documentation

- [Complete Ladder Logic](Documentation/Ladder_Logic.pdf)
- [Project Report](Documentation/Project_Report.pdf)
- [Original PLC Program](PLC_Project/Automated_Car_Wash.ACD)

## Author

**Emiliano Vega Gomez**

Mechatronics Engineering Technology  
Rochester Institute of Technology
