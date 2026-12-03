# Interface Control Document: Nile Water-Quality Satellite

Small satellite that monitors turbidity and algae along the Nile.

System owner: **Systems**. This document is generated from the CDF model; edit the model, not this file.

| Subsystems | Parts | Total mass | Interfaces | Open ports | Elements without an owner |
| --- | --- | --- | --- | --- | --- |
| 5 | 8 | 6.05 kg (8 of 8 parts weighed) | 4 | 1 | 1 |

## 1. Product breakdown

### Attitude control

Responsible discipline: **Attitude control**. Subsystem mass: **0.2 kg** (2 of 2 parts weighed).

| Part | Responsible discipline | Mass | Ports |
| --- | --- | --- | --- |
| Magnetorquer | Attitude control | 0.15 kg | none |
| Sun sensor | unassigned | 0.05 kg | SunSensor.Attitude_Out (Out) |

### Communications

Responsible discipline: **Communications**. Subsystem mass: **0.25 kg** (1 of 1 parts weighed).

| Part | Responsible discipline | Mass | Ports |
| --- | --- | --- | --- |
| S-band radio | Communications | 0.25 kg | Radio.Data_In (In) |

### Data handling

Responsible discipline: **Systems**. Subsystem mass: **0.3 kg** (1 of 1 parts weighed).

| Part | Responsible discipline | Mass | Ports |
| --- | --- | --- | --- |
| Flight computer | Systems | 0.3 kg | Computer.Data_Out (Out), Computer.Data_In (In) |

### Power

Responsible discipline: **Power**. Subsystem mass: **1.7 kg** (2 of 2 parts weighed).

| Part | Responsible discipline | Mass | Ports |
| --- | --- | --- | --- |
| Battery | Power | 0.6 kg | Battery.Power_Out (Out) |
| Solar panels | Power | 1.1 kg | none |

### Payload

Responsible discipline: **Payload**. Subsystem mass: **3.6 kg** (2 of 2 parts weighed).

| Part | Responsible discipline | Mass | Ports |
| --- | --- | --- | --- |
| Image processor | Payload | 0.4 kg | Processor.Data_Out (Out), Processor.Data_In (In) |
| Water-quality imager | Payload | 3.2 kg | Imager.Power_In (In), Imager.Data_Out (Out) |

## 2. Interfaces

| Interface | From (port, part, discipline) | To (port, part, discipline) | Carries | Coordination |
| --- | --- | --- | --- | --- |
| Battery_to_Imager | Battery.Power_Out, Battery, Power | Imager.Power_In, Water-quality imager, Payload | Bus power | Coordinated |
| Computer_to_Radio | Computer.Data_Out, Flight computer, Systems | Radio.Data_In, S-band radio, Communications | Downlink packets | No recorded exchange |
| Processor_to_Computer | Processor.Data_Out, Image processor, Payload | Computer.Data_In, Flight computer, Systems | Water-quality products | Coordinated |
| Imager_to_Processor | Imager.Data_Out, Water-quality imager, Payload | Processor.Data_In, Image processor, Payload | Raw images | Same discipline |

"No recorded exchange" means the two disciplines are connected in hardware but no data exchange between their activities is on record yet.

## 3. Open points
- Port **SunSensor.Attitude_Out** (Out) on Sun sensor is not connected.
- **Sun sensor** has no responsible discipline.
- Interface **Computer_to_Radio**: no recorded exchange.
