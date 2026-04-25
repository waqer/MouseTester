<img width="1920" height="1344" alt="Mouse-Button-Fault-Tester-04-25-2026_03_48_PM" src="https://github.com/user-attachments/assets/40d57142-e6d5-46b7-a01d-f699cd54b423" />


### Mouse Fault Detector 

---

## Overview

Mouse Fault Detector is a lightweight tool to test your mouse buttons and detect **ghost double-click issues** caused by faulty hardware switches.

It automatically detects:
- Left button
- Middle button
- Right button

No setup needed — just click and observe results.

---

## Interface Summary

### Status Cards

Each mouse button has a live status card:

- **Left Button**
- **Middle Button**
- **Right Button**

Each card shows:
- Health status (Healthy / Untested / Faulty)
- Ghost clicks count
- Total clicks

Example:

Left Button  
Healthy  
0 ghost / 2 clicks  

---

## Event Log

Shows all recorded clicks in real-time.

Example:

Event Log (2)

15:32:35.453  
Left  
Single  
466ms  

15:32:34.986  
Left  
Single  
—  

### Columns explained:
- **Time** → Exact timestamp of click  
- **Button** → Left / Middle / Right  
- **Type** → Single or Ghost  
- **Gap** → Time since previous click  

---

## Detailed Stats

Provides overall test statistics:

Total Clicks: 2  
Ghost Double-Clicks: 0  
Overall Fault Rate: 0.0%  
Fastest Ghost Gap: —  

### Meaning:
- **Total Clicks** → All clicks recorded  
- **Ghost Double-Clicks** → Faulty rapid clicks detected  
- **Fault Rate** → Percentage of ghost clicks  
- **Fastest Gap** → Smallest interval between ghost clicks  

---

## Settings

### Ghost Detection Threshold

300ms

Two clicks within this time window are considered a **ghost double-click**.

### Guidelines:
- **80–200ms** → Detects real hardware faults  
- **250–350ms (Recommended)** → Balanced detection  
- **400–500ms** → Matches OS double-click speed  

> Most faulty switches produce gaps under **200ms**

---

## Reset Option

↺ Reset All

Resets:
- All click counts  
- Ghost detections  
- Event log  
- Statistics  

---

## How to Use

1. Open the app  
2. Click anywhere inside the test area  
3. Use each mouse button naturally  
4. Observe the status cards  
5. Expand logs if needed  

---

## Health Indicators

| Status    | Meaning |
|----------|--------|
| Healthy  | No ghost clicks detected |
| Untested | No data yet |
| Faulty   | Ghost clicks detected |

---

## Tips

- Test each button **10–20 times** for accuracy  
- Click naturally (don’t intentionally double-click)  
- Focus on **ghost detections**, not total clicks  
- Use recommended threshold (300ms)  

---

## Summary

Mouse Fault helps you quickly determine whether your mouse buttons are:
- Working correctly  
- Starting to degrade  
- Or failing due to hardware issues  
