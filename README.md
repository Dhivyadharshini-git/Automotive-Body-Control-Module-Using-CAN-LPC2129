# Automotive Body Control Module Using CAN (LPC2129)

A 4-node CAN bus project built on NXP **LPC2129** (ARM7TDMI-S) microcontrollers
that simulates a simplified automotive **Body Control Module (BCM)**. A master
node reads three push-buttons and broadcasts CAN messages over the on-chip
CAN2 controller; three slave nodes each listen for their own message ID and
drive an actuator — left/right turn indicators and a wiper motor.

## Features

- Master node with 16x2 character LCD status display and 3-button input
- CAN2 peripheral driven directly via LPC21xx registers (no external CAN library)
- 3 independent slave nodes, each filtering on its own 11-bit CAN ID
- UART0 debug logging (115200 baud) on every node
- Simple H-bridge control for the wiper motor's forward/reverse sweep

## Network Topology

| Node              | Role        | CAN ID  | Trigger                      | Action |
|-------------------|-------------|---------|-------------------------------|--------|
| `Master`          | Transmitter | —       | Sw1 / Sw2 / Sw3 on P0.14–16   | Sends the matching ID below; shows status on LCD |
| `Left_Indicator`  | Receiver    | `0x010` | CAN frame with ID `0x010`     | Blinks LED (P0.17) 10x @ 500 ms |
| `Right_Indicator` | Receiver    | `0x020` | CAN frame with ID `0x020`     | Blinks LED (P0.17) 10x @ 500 ms |
| `Wiper`           | Receiver    | `0x030` | CAN frame with ID `0x030`     | Drives H-bridge (P0.12/P0.13) to sweep motor forward/back 10x |

All nodes share one physical CAN2 bus (P0.23 = RD2, P0.24 = TD2) running at
**125 kbps** (`C2BTR = 0x001C001D`, PCLK = 60 MHz). Every node accepts all
frames in hardware (`AFMR = 0x2`) and filters by ID in software.

## Repository Structure

```
├── Master/
│   ├── src/
│   │   └── TransmittingNode.c    # main: button polling, LCD status, CAN_Tx
│   └── inc/
│       ├── CANheader.h           # CAN2 config, CAN_Tx/CAN_Rx, CAN2_MSG struct
│       ├── CAN_UART0header.h     # UART0 driver
│       ├── LCD_4bitheader.h      # 4-bit HD44780 LCD driver
│       └── CANDelay.h            # Timer0-based blocking delay (s/ms/us)
│
├── Left_Indicator/
│   ├── src/
│   │   └── Receiveingnode.c      # main: CAN_Rx loop, UART debug, actuator drive
│   └── inc/
│       ├── CANheader.h
│       ├── CAN_UART0header.h
│       └── CANDelay.h
│
├── Right_Indicator/
│   ├── src/
│   │   └── Receiveingnode.c
│   └── inc/
│       ├── CANheader.h
│       ├── CAN_UART0header.h
│       └── CANDelay.h
│
├── Wiper/
│   ├── src/
│   │   └── Receiveingnode.c
│   └── inc/
│       ├── CANheader.h
│       ├── CAN_UART0header.h
│       └── CANDelay.h
```

Each node folder is a standalone Keil µVision project source set, split into
`src/` (application `.c` file) and `inc/` (drivers and headers). Headers are
duplicated per node rather than shared, and only `Master` includes the LCD
driver since it's the only node with a display.

## How It Works

1. **Master** displays "Body Control Module" on the LCD and polls three
   active-low push-buttons in a loop.
2. On a press, it transmits a zero-payload CAN **data frame** (DLC = 0) whose
   ID alone identifies the requested action — no data bytes are needed.
3. Each **slave** blocks on `CAN_Rx()`, logs every received ID over UART0,
   and — if the ID matches its own — runs its actuator pattern once before
   returning to listen for the next frame.

## Hardware

- MCU: NXP LPC2129 (ARM7TDMI-S), one board per node
- CAN: on-chip CAN2 controller, 125 kbps, common bus with 120 Ω termination at each end
- Master: 16x2 character LCD (4-bit mode), 3 push-buttons
- Indicator nodes: 1 LED each
- Wiper node: LED + 2-pin H-bridge for a DC motor
- Debug: UART0 @ 115200 baud on every node

## Building & Flashing

1. Open Keil µVision, create an ARM7/LPC2129 project per node folder.
2. Add that node's `.c` file and its headers to the project.
3. Build to produce a `.hex` file.
4. Flash via Flash Magic (ISP over UART0) or JTAG.
5. Wire all boards' CAN2 pins together on one bus with shared GND and
   termination resistors at the two physical ends.

## Known Limitations / Ideas for Improvement

- No explicit "OFF" message — receivers run a fixed 10-cycle pattern per
  trigger rather than tracking ON/OFF state.
- Blocking delays throughout mean a node is unresponsive to new CAN traffic
  while running its actuator pattern; interrupt/timer-driven timing would
  scale better.
- Hardware CAN acceptance filtering is unused (`AFMR = 0x2` accepts
  everything); with more nodes, hardware filters would reduce CPU load.
- DLC is always 0 — extending `byteA`/`byteB` would allow richer payloads
  (e.g., variable speed/brightness) instead of ID-only signaling.