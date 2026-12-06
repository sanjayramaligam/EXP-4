# EXPERIMENT NO. 4 – HALF WAVE AND FULL WAVE BRIDGE RECTIFIERS

| Name: SANJAY S | | Reg. No.: 26011909  | |
|---|---|---|---|
| Date: 06/12/2026 | | Batch / Section: 26ODJ166 | |

---

## AIM

To study the half wave and full wave bridge rectifiers with and without filter and to observe their input and output waveforms using Proteus.

## COMPONENTS AND EQUIPMENT REQUIRED

| S. No. | Components / Equipment |
|:---:|:---|
| 1 | Diodes |
| 2 | Resistor (load) |
| 3 | Capacitors (filter) |
| 4 | Step-down transformer |
| 5 | Voltmeter |
| 6 | Ammeter |
| 7 | Breadboard |
| 8 | CRO |
| 9 | Connecting wires |
| 10 | Simulation software – Proteus Design Suite |

## THEORY

A rectifier changes AC to DC and is an essential part of a power supply. The unique property of a diode, permitting current to flow in only one direction, is utilised in rectifiers.

### Half wave rectifier

Mains supply is applied to the primary of the step-down transformer. All the positive half cycles of the stepped-down AC supply pass through the diode and all the negative half cycles are eliminated. The peak value of the output voltage is less than the peak value of the input voltage by about 0.6 V because of the voltage drop across the diode. For a half wave rectifier, **Vrms = Vm/2** and **Vdc = Vm/π**, where Vrms is the RMS value of the output, Vdc is the average value of the output and Vm is the peak value of the output.

### Full wave bridge rectifier

During the positive half cycle of the secondary voltage, diodes D1 and D3 are forward biased and D2 and D4 are reverse biased, so current flows through the secondary winding, D1, the load resistor and D3. During the negative half cycle, D2 and D4 are forward biased and D1 and D3 are reverse biased, so current flows through the secondary winding, D2, the load resistor and D4. In both half cycles the current through the load resistor is in the same direction. The peak output voltage is less than the peak input voltage by about 1.2 V due to the drop across two diodes. For a full wave bridge rectifier, **Vrms = Vm/√2** and **Vdc = 2Vm/π**.

### Filters

All rectifier outputs contain a considerable amount of ripple in addition to the DC component. To remove the AC components, a filter is connected at the output of the rectifier. Capacitor input, choke input, RC, CRC, LC and CLC filters are commonly used; the capacitor input filter is the simplest and cheapest. A high-value capacitor C is connected in shunt with the load resistor RL. The capacitor charges to the peak voltage when a half cycle appears at the output. After the peak, the capacitor discharges slowly through RL, since the diode is reverse biased by the capacitor voltage. Before the capacitor voltage drops substantially, the next output cycle arrives and the capacitor recharges to the peak.

## PROCEDURE

1. Wire up the half wave rectifier circuit without capacitor after testing all the components.
2. Switch on the mains supply. Observe the transformer secondary voltage waveform and the output voltage waveform across the load resistor simultaneously on the CRO.
3. Connect the capacitor filter across the load and observe the waveforms. Repeat for different capacitor values.
4. Repeat the above steps for the full wave bridge rectifier.
5. Simulate both rectifiers, with and without filter, in Proteus and capture the input and output waveforms on the virtual oscilloscope.

## CIRCUIT DIAGRAMS

### Half wave rectifier without filter

<img width="962" height="485" alt="WhatsApp Image 2026-12-04 at 11 48 22 PM" src="https://github.com/user-attachments/assets/70ceb9c8-cf5f-4ffe-977f-aced70387c23" />



**Figure 1:** Half wave rectifier without filter
<img width="983" height="703" alt="WhatsApp Image 2026-11-21 at 11 00 42 PM" src="https://github.com/user-attachments/assets/c5e67d25-1ef8-4436-a900-86d3188a0d09" />


### Half wave rectifier with filter

<img width="991" height="385" alt="WhatsApp Image 2026-12-04 at 9 57 22 PM (1)" src="https://github.com/user-attachments/assets/d01db6f9-9d63-4cc3-ba3b-03a48aa3a3a7" />



**Figure 2:** Half wave rectifier with filter
<img width="983" height="812" alt="image" src="https://github.com/user-attachments/assets/e43c603f-1b00-4dbd-9d87-06e4c4faa58c" />




### Full wave bridge rectifier without filter

<img width="1144" height="445" alt="WhatsApp Image 2026-12-04 at 9 57 22 PM" src="https://github.com/user-attachments/assets/04702a41-b703-438b-b701-380df025e8a0" />


**Figure 3:** Full wave bridge rectifier without filter
<img width="1033" height="607" alt="image" src="https://github.com/user-attachments/assets/68ae1da7-7559-4a6c-b36c-063b0e47a3b8" />

### Full wave bridge rectifier with filter

<img width="1280" height="444" alt="WhatsApp Image 2026-12-04 at 9 57 12 PM" src="https://github.com/user-attachments/assets/59b14d22-2ba0-43ba-a7f8-a6d6971a58d4" />


**Figure 4:** Full wave bridge rectifier with filter
<img width="872" height="851" alt="image" src="https://github.com/user-attachments/assets/36cc2d77-8abc-4397-a993-1902bc1b5c3e" />


## SIMULATION AND WAVEFORMS USING PROTEUS

Build each rectifier in Proteus, with and without the capacitor filter. Use the virtual oscilloscope to display the input (secondary) and output waveforms together, and paste the screenshots below.

### Half wave rectifier without filter – waveform

<img width="1040" height="667" alt="image" src="https://github.com/user-attachments/assets/b7b5b29a-4e2c-4803-bc76-b8c3954c5c92" />


**Figure 5:** Proteus waveform – half wave rectifier without filter

### Half wave rectifier with filter – waveform

<img width="1038" height="662" alt="image" src="https://github.com/user-attachments/assets/70046623-5dac-4d9f-8d07-387cda1c17be" />


**Figure 6:** Proteus waveform – half wave rectifier with filter

### Full wave bridge rectifier without filter – waveform

<img width="1037" height="667" alt="image" src="https://github.com/user-attachments/assets/ea6139de-31fc-4fa6-955a-03d7717c9d05" />


**Figure 7:** Proteus waveform – full wave bridge rectifier without filter

### Full wave bridge rectifier with filter – waveform

<img width="1037" height="660" alt="image" src="https://github.com/user-attachments/assets/b5c1a154-8428-4327-9845-ef1f9d9217a3" />


**Figure 8:** Proteus waveform – full wave bridge rectifier with filter

## FORMULAE

### A. Half wave rectifier

- Average (DC) voltage: **Vdc = Vm / π**
- Average (DC) current: **Idc = Im / π**
- RMS voltage: **Vrms = Vm / 2**
- RMS current: **Irms = Im / 2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 1.21**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 40.6 %**
- Form factor: **FF = Vrms / Vdc = 1.57**
- Peak factor: **PF = Vm / Vrms = 2**
- Peak inverse voltage: **PIV = Vm**

### B. Full wave bridge rectifier

- Average (DC) voltage: **Vdc = 2Vm / π**
- Average (DC) current: **Idc = 2Im / π**
- RMS voltage: **Vrms = Vm / √2**
- RMS current: **Irms = Im / √2**
- Ripple factor: **γ = √[(Vrms / Vdc)² − 1] = 0.482**
- Rectification efficiency: **η = Pdc / Pac × 100 = (Idc² RL) / (Irms² RL) × 100 = 81.2 %**
- Form factor: **FF = Vrms / Vdc = 1.11**
- Peak factor: **PF = Vm / Vrms = √2 = 1.414**
- Peak inverse voltage: **PIV = Vm**

### C. With capacitor filter

- Half wave: **γ = 1 / (2√3 f C RL)**
- Full wave bridge: **γ = 1 / (4√3 f C RL)**

### D. Regulation

- **% Regulation = (VNL − VFL) / VFL × 100**

Vm – peak output voltage; Im – peak load current (Im = Vm / RL); RL – load resistance; f – supply frequency (50 Hz); C – filter capacitance; VNL – no-load voltage; VFL – full-load voltage.

## RESULT

Thus, the input and output waveforms of the half wave and full wave bridge rectifiers with and without filter were observed using Proteus.
