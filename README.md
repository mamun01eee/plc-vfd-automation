<p align="center"><img src="https://raw.githubusercontent.com/mamun01eee/mamun01eee/main/assets/banner.svg" width="100%" alt="Abdullah Al Mamun: Power Sector and Industrial Electrical"/></p>

# PLC and VFD Automation

### Supporting automation: VFD motor speed control and PLC conveyor control

By [Abdullah Al Mamun](https://github.com/mamun01eee), Meherpur, Bangladesh. Live interactive diagrams: [Portfolio](https://mamun01eee.github.io/abdullah-al-mamun-portfolio/)

## Overview

Industrial automation as a supporting skill alongside power sector and industrial electrical work: VFD motor speed control and PLC based conveyor control, from industrial automation training at BM Engineering Firm, Rajshahi.

## FIG. 16: VFD Motor Speed Control

![VFD Motor Speed Control diagram](diagrams/fig-16-vfd-motor-speed-control.svg)

Variable speed without wasting energy: MCCB and line choke feed the drive, the VFD varies frequency and voltage to the motor, controlled from push buttons and a speed reference.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| MCCB | INCOMER | MCCB sized to drive input current protects the feeder cable. |
| Line Choke | INPUT FILTER | Input choke reduces harmonics and protects the drive rectifier from supply transients. |
| VFD Drive | SPEED CONTROL | The drive rectifies AC to DC, then inverts it back at variable frequency: motor speed follows frequency. |
| Motor | DRIVEN LOAD | Motor runs from soft start to full speed; cooling checked at sustained low speed. |
| Control Station | OPERATOR CONTROL | Start/stop push buttons and speed potentiometer wired to drive terminals; fault relay drives a trip lamp. |

### Sequence and checks

- **Parameters:** motor nameplate voltage, current, frequency and ramp times set before first run.
- **Protection:** drive electronic overload set to motor FLC; no contactor between drive and motor switched under load.
- **Energy:** fan and pump loads save heavily at reduced speed.

**Tags:** VFD, Motor control, Energy saving

## FIG. 30: PLC-Based Conveyor Control

![PLC-Based Conveyor Control diagram](diagrams/fig-30-plc-based-conveyor-control.svg)

Industrial automation in one line: sensors and push buttons into the PLC, logic inside, contactors and lamps out: with overload and emergency stop hardwired, never only in software.

### Components and blocks

| Block | Rating / state | What it does |
| --- | --- | --- |
| Sensors | INPUTS | Photo-eye detects product, limit switches confirm position; inputs wired to PLC terminals. |
| Push Buttons | OPERATOR INPUTS | Start/stop are PLC inputs; emergency stop is hardwired in the contactor circuit as well. |
| PLC Controller | CONTROL LOGIC | Ladder logic sequences the conveyor, counts product and raises jam alarms after a timer. |
| Contactor Output | OUTPUTS | PLC outputs drive contactors through interposing relays where load current demands it. |
| Conveyor Motor | DRIVEN LOAD | Motor with overload relay; its trip contact feeds back to the PLC as a fault input. |

### Sequence and checks

- **Safety:** E-stop and overload act in hardware; PLC only monitors and reports.
- **Sequence:** downstream conveyor starts first, stops last: no product pile-up.
- **Diagnostics:** input/output LEDs and HMI alarm text make faults quick to find.

**Tags:** PLC, Conveyor, Automation

## Related

- All 30 electrical projects: https://github.com/mamun01eee/electrical-projects
- Live portfolio: https://mamun01eee.github.io/abdullah-al-mamun-portfolio/
- GitHub profile: https://github.com/mamun01eee
- LinkedIn: https://www.linkedin.com/in/abdullah-al-mamun-842561458
- Email: mamun01eee@gmail.com
