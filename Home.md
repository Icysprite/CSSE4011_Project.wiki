# Black-Valetudo: Air Quality Evaluation in Building 78

**Long Title:** BLE Data Muling System for Environmental and Air Quality Evaluation in Building 78  
**Short Title:** Black-Valetudo  
**Contributors:** You Lu, Jing Wong  

---

## Contents

1. Project Overview and Scenario  
2. System Architecture  
3. Hardware and Sensor Integration  
4. BLE Data Muling Communication Design  
5. Software and Dashboard Design  
6. Data Analysis and Algorithm Scheme  
7. DIKW Pyramid Abstraction  
8. Zephyr RTOS Features  
9. Deliverables and KPIs  
10. Team Member Roles  
11. Timeline  
12. Current Progress and Risks  

---

## 1. Project Overview and Scenario

This project develops a BLE-based data muling system for environmental and air quality evaluation in Building 78. The system uses fixed sensor nodes to collect environmental data such as temperature, humidity, pressure, and available air quality/gas readings. Instead of continuously transmitting data to a base station, each fixed sensor node stores readings locally.

A mobile mule node is carried through the building and collects stored records from nearby fixed sensor nodes using Bluetooth Low Energy. The mobile mule later connects to a base node and uploads the collected data. The base node forwards the data to a PC dashboard, where the readings are visualised and analysed.

The project demonstrates a low-power embedded sensing approach where data is collected using a store-carry-forward method. This is useful for locations where fixed sensor nodes may not have continuous connection to a base station or where constant wireless transmission is undesirable for power saving.

---

## 2. System Architecture

The system contains four main parts:

1. **Fixed Sensor Nodes**  
   Thingy:52 boards are placed in selected locations. Each node periodically samples environmental sensors, stores records locally, and advertises its availability over BLE.

2. **Mobile Data Mule Node**  
   An nRF52840 board acts as the mobile mule. It scans for fixed sensor nodes, connects over BLE, requests stored data, and saves the collected records.

3. **Base Node**  
   A second nRF52840 board acts as the base station. It receives uploaded records from the mobile mule through BLE and forwards the data to the PC dashboard through USB serial.

4. **PC Dashboard**  
   The dashboard displays collected sensor readings, node status, data freshness, and calculated environmental condition scores.

### Overall Workflow

```text
Fixed sensor node samples data
→ Sensor node stores records locally
→ Mobile mule scans and connects over BLE
→ Mule downloads stored records
→ Mule moves to base node
→ Mule uploads records over BLE
→ Base forwards data to dashboard
→ Dashboard analyses and visualises environmental condition