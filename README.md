# Four-Floor Elevator Controller

### Digital Logic Design | NI Multisim | FSM-Based Control System

<p align="center">
  <strong>A Digital Logic Based Elevator Control System</strong>
</p>

---
<img width="1650" height="1275" alt="finalversion4_page-0001" src="https://github.com/user-attachments/assets/e92ab464-3a1b-4f03-8f76-f49c3b590d58" />


## Project Overview

The Four-Floor Elevator Controller is a digital logic design project that simulates the operation of an elevator serving four floors (F0, F1, F2, and F3).

The system is designed using sequential and combinational logic circuits in **NI Multisim**. It uses a Finite State Machine (FSM) to control elevator movement, process floor requests, select directions, and manage automatic door operation.

The main objective is to demonstrate how digital logic components can work together to implement a practical control system without relying on a microcontroller.

## Features

- Four-floor elevator control (F0–F3).
- Individual floor request inputs.
- Request storage using digital registers.
- Automatic UP and DOWN direction selection.
- Floor tracking using a digital counter.
- Timer-based floor movement.
- Automatic door operation.
- Handling of multiple pending floor requests.
- FSM-based control architecture.
- Active-high asynchronous reset.

## System Architecture

The controller is divided into six main functional blocks:

| Block              | Function                                                       |
| ------------------ | -------------------------------------------------------------- |
| FSM / Control Unit | Controls the overall elevator operation and state transitions. |
| Request Register   | Stores incoming floor requests.                                |
| Floor Decoder      | Identifies the current floor and generates clearing signals.   |
| Request Checker    | Checks pending requests and determines the required direction. |
| Floor Counter      | Tracks the elevator's current floor.                           |
| Timer Counter      | Controls movement and door timing intervals.                   |

### Elevator Operation

The controller uses four main FSM states:

1. **IDLE:** Waits for floor requests and checks pending requests.
2. **MOVE_UP:** Moves the elevator upward.
3. **MOVE_DOWN:** Moves the elevator downward.
4. **OPEN:** Stops the elevator and activates the door.

The controller follows these operating rules:

- One floor transition requires three clock cycles.
- The elevator maintains its current direction while requests remain ahead.
- If no requests remain ahead but requests exist behind, the elevator reverses direction.
- The door remains open for four clock cycles at the destination.
- A request for the current floor can activate the door without elevator movement.

## Simulation Environment

**Software:** NI Multisim 14

**Design approach:** Digital logic using sequential and combinational components.

**Main components:** Flip-flops, counters, multiplexers, decoders, logic gates, and associated digital components.

## Testing and Verification

The complete digital logic circuit was implemented and tested in NI Multisim.

The following behaviours were evaluated:

| Test Case               | Expected Behaviour                                         |
| ----------------------- | ---------------------------------------------------------- |
| Floor 1 request         | Elevator moves towards F1.                                 |
| Floor 3 request         | Elevator moves upward when required.                       |
| Floor 0 request         | Elevator moves downward when required.                     |
| Multiple floor requests | Controller selects direction based on pending requests.    |
| Destination reached     | Elevator stops and opens the door.                         |
| Door timing             | Door remains open for four clock cycles.                   |
| Current floor request   | Door opens without unnecessary movement.                   |
| Reset                   | Registers and counters return to their initial conditions. |

Screenshots and simulation waveforms will be included in the repository as testing evidence.

## Project Structure

```text
Four-floor-elevator/
│
├── README.md
│
├── Multisim/
│   └── Final version 2.ms14
│
├── Documentation/
│   └── Project Report.pdf
│
├── Circuit_Diagrams/
│   ├── FSM.png
│   ├── Datapath.png
│   └── Block_Diagram.png
│
├── Screenshots/
│   ├── Complete_Circuit.png
│   ├── Simulation_Results.png
│   └── Logic_Analyzer.png
│
└── BOM/
    └── Components_List
```

*The folder structure represents the intended organization of project files. Some folders may be added as documentation and evidence are uploaded.*

## How to Open the Project

1. Clone or download this repository.
2. Install NI Multisim 14 or a compatible version.
3. Locate the `.ms14` simulation file.
4. Open the file in NI Multisim.
5. Run the simulation and interact with the floor request inputs.
6. Observe the elevator's floor indicators, direction signals, and door output.

## Development Challenges and Learning

During development, different functional blocks were designed and integrated into the complete controller.

Some of the main challenges included:

- Designing the FSM transition logic.
- Correctly storing and clearing floor requests.
- Integrating the request checker with the direction control.
- Debugging counter connections and timing behaviour.
- Ensuring correct coordination between the control unit and datapath.

This project provided practical experience with FSM design, digital counters, registers, multiplexers, combinational logic, and system-level debugging.

## Current Project Status

- [x] FSM design and implementation
- [x] Request register
- [x] Floor decoder
- [x] Request checker
- [x] Floor counter
- [x] Timer counter
- [x] Integration of functional blocks
- [x] Multisim simulation and testing
- [ ] Physical breadboard implementation
- [ ] Physical elevator model demonstration

**Note:** The current implementation is a Multisim simulation. Physical hardware implementation is a separate future stage.

## Future Improvements

- Build the complete controller on physical breadboards.
- Develop a physical four-floor elevator model.
- Integrate a motor and motor driver.
- Add physical floor indicators and request buttons.
- Demonstrate the controller using real hardware.

## Repository

**GitHub:** [https://github.com/muhammad-awais-asif/Four-floor-elevator](https://github.com/muhammad-awais-asif/Four-floor-elevator)




