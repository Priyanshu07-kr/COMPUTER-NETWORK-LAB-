# Lab Assignment 4: Transmission Failure Demonstration

---

## Description

This experiment demonstrates how communication is affected when a network link fails. By intentionally disconnecting a cable during transmission, packet failures and recovery behavior are observed.

---

## Steps to Perform the Experiment

1. Create a network with:

   * 1 Switch
   * 2 PCs

2. Connect both PCs to the switch

3. Assign IP addresses:

   * PC1 → 192.168.40.1
   * PC2 → 192.168.40.2

4. Start continuous ping:

   * From PC1 to PC2

5. Observe normal communication

6. Disconnect cable:

   * Remove connection between PC2 and switch
   * Observe ping failure

7. Reconnect cable:

   * Restore connection
   * Observe communication recovery

---

## Learnings

* Network communication depends on physical link availability
* Link failure results in packet loss and timeout
* ICMP packets fail when destination is unreachable
* Communication resumes after link restoration
* Small delay occurs during recovery

---

## Observations

* Initial ping was successful
* After cable removal, packets failed (timeout)
* After reconnection, communication resumed

---

## Files Included

* Packet Tracer file (.pkt)
* Screenshots of failure and recovery
* README documentation

---
