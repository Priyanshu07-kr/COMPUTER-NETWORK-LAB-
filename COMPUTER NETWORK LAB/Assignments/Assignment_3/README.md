# Lab Assignment 3: Effect of Network Load on Delay and Packet Drops

---

## Description

This experiment demonstrates how network performance is affected by traffic load. By generating single and multiple simultaneous pings, the behavior of delay, congestion, and packet handling in a LAN is observed using Simulation Mode.

---

## Steps to Perform the Experiment

1. Create a network with:

   * 1 Switch
   * 6 PCs

2. Connect all PCs to the switch

3. Assign IP addresses:

   * PC1 → 192.168.10.1
   * PC2 → 192.168.10.2
   * PC3 → 192.168.10.3
   * PC4 → 192.168.10.4
   * PC5 → 192.168.10.5
   * PC6 → 192.168.10.6

4. Switch to Simulation Mode

5. Baseline Test:

   * Send ping from PC1 → PC6
   * Observe smooth communication

6. High Traffic Test:

   * Send multiple pings simultaneously:

     * PC1 → PC6
     * PC2 → PC5
     * PC3 → PC4
   * Observe packet flow

7. Analyze event list and packet timing

---

## Learnings

* Network delay increases with traffic load
* Multiple simultaneous transmissions cause congestion
* Packets may experience queueing at the switch
* Event list becomes more complex under high traffic
* Network performance degrades as load increases

---

## Comparison: Low vs High Traffic

| Low Traffic          | High Traffic        |
| -------------------- | ------------------- |
| Single packet flow   | Multiple packets    |
| No delay             | Increased delay     |
| Smooth communication | Congestion observed |
| Clear event list     | Crowded event list  |

---

## Files Included

* Packet Tracer file (.pkt)
* Screenshots of simulation
* README documentation

---
