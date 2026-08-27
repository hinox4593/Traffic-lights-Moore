[README.md](https://github.com/user-attachments/files/31532467/README.md)
# Traffic Light Controller Using Moore FSM

## Project Objective

The objective of this project is to design and simulate a four-state Traffic Light Controller using a Moore Finite State Machine (FSM) in Verilog.

The controller manages traffic flow between two directions: North-South (NS) and East-West (EW). The main objective is to demonstrate how a sequential digital system uses states and clock signals to control outputs. The controller follows a fixed cyclic sequence while ensuring that both directions are never assigned a GREEN signal simultaneously.

This project demonstrates fundamental VLSI concepts including Finite State Machines, sequential logic, state encoding, RTL design, simulation, and waveform analysis.

---

## Moore FSM Concept

This project uses a Moore Finite State Machine.

In a Moore FSM, the outputs depend only on the present state of the system. Therefore, each state of the Traffic Light Controller has a predefined output combination for the North-South and East-West traffic lights.

The FSM continuously cycles through four states.

---

## State Sequence

| State | State Value | North-South Light | East-West Light |
|-------|-------------|-------------------|-----------------|
| S0 | 00 | GREEN | RED |
| S1 | 01 | YELLOW | RED |
| S2 | 10 | RED | GREEN |
| S3 | 11 | RED | YELLOW |

The state transition sequence is:

S0 → S1 → S2 → S3 → S0 → ...

This sequence allows the North-South direction to complete its GREEN and YELLOW phases before the East-West direction receives its GREEN signal.

---

## State Transition Diagram

        ┌───────┐
        │  S0   │
        │NS: G  │
        │EW: R  │
        └───┬───┘
            ↓
        ┌───────┐
        │  S1   │
        │NS: Y  │
        │EW: R  │
        └───┬───┘
            ↓
        ┌───────┐
        │  S2   │
        │NS: R  │
        │EW: G  │
        └───┬───┘
            ↓
        ┌───────┐
        │  S3   │
        │NS: R  │
        │EW: Y  │
        └───┬───┘
            ↓
           S0

---

## Design Implementation

The Traffic Light Controller was implemented in Verilog using the following components:

### 1. State Register

A two-bit register called `current_state` stores the present state of the Traffic Light Controller.

The four states are encoded as:

S0 = 00  
S1 = 01  
S2 = 10  
S3 = 11

The state changes synchronously with the clock signal.

### 2. Next-State Logic

The `next_state` logic determines the next state of the controller according to the fixed cyclic sequence:

S0 → S1 → S2 → S3 → S0

### 3. Output Logic

The outputs `ns_light` and `ew_light` are generated based only on the current state. This confirms that the design follows the Moore FSM architecture.

The traffic light encoding used is:

RED = `2'b00`  
YELLOW = `2'b01`  
GREEN = `2'b10`

### 4. Reset Operation

When the reset signal is active, the FSM is initialized to State S0.

The initial traffic condition is:

- North-South: GREEN
- East-West: RED

---

## Simulation and Waveform Analysis

The design was simulated using Icarus Verilog on EDA Playground, and the waveform was viewed using EPWave.

The important signals observed in the waveform are:

- `clk` - Clock signal controlling state transitions
- `reset` - Initializes the FSM
- `current_state[1:0]` - Shows the present state of the controller
- `next_state[1:0]` - Shows the state that will be entered next
- `ns_light[1:0]` - North-South traffic light output
- `ew_light[1:0]` - East-West traffic light output

### Waveform Inference

The waveform confirms the correct operation of the Moore FSM Traffic Light Controller.

Initially, the reset signal is active, initializing the controller to its starting condition. After reset is released, the `current_state` signal repeatedly follows the sequence:

0 → 1 → 2 → 3 → 0 → 1 → 2 → 3 → ...

The state transitions occur in synchronization with the clock signal.

The waveform shows the following output behavior for each state:

- When `current_state = 0`, the North-South direction is GREEN and the East-West direction is RED.
- When `current_state = 1`, the North-South direction changes to YELLOW while the East-West direction remains RED.
- When `current_state = 2`, the North-South direction becomes RED and the East-West direction changes to GREEN.
- When `current_state = 3`, the North-South direction remains RED while the East-West direction changes to YELLOW.

After State 3, the FSM returns to State 0 and repeats the traffic signal cycle.

The waveform also shows the relationship between `current_state` and `next_state`, demonstrating that the next state is determined before the following clock transition.

Most importantly, the waveform verifies that the North-South and East-West directions are never assigned GREEN simultaneously. This confirms the intended safe alternating operation of the Traffic Light Controller.

Therefore, the EPWave simulation proves that the state transitions, output generation, clock synchronization, and reset operation are functioning correctly.

---

## Simulation Result

The simulation successfully demonstrates:

- Correct transition through all four states
- Proper reset initialization
- Correct traffic light output for each state
- Clock-synchronized state transitions
- Safe operation with no simultaneous GREEN signals
- Correct Moore FSM behavior verified through the EPWave waveform

---

## Tools Used

- Verilog HDL - RTL design
- EDA Playground - Online simulation environment
- Icarus Verilog - Verilog simulator
- EPWave - Waveform viewer

---

## Conclusion

This project successfully implements a four-state Moore FSM-based Traffic Light Controller using Verilog.

The project demonstrates how a sequential digital system stores its current state, transitions between states using a clock signal, and generates outputs based solely on the current state. The simulation and EPWave waveform confirm the correct cyclic operation of the controller.

This project provides practical experience with Finite State Machines, state encoding, sequential logic, RTL design, simulation, and waveform analysis, which are fundamental concepts in VLSI and digital system design.
