# 8-Bit Transistor-Level Accumulator CPU

A single-cycle 8-bit CPU built in **Logisim-evolution** from NMOS transistors and pull-up resistors, with no built-in gates, registers or memories. Every block, from the NOR and NAND gates up to the registers and the instruction ROM, is built from transistors. The design is the plan for a discrete-transistor breadboard build using 2N7000 MOSFETs.

The instruction set is a small accumulator architecture inspired by RISC-V and the CS 61C single-cycle datapath, cut down to the minimum that still computes something useful.

Check out some more @ https://docs.google.com/document/d/1qZoyY5hgI8gDbA3fRcDpzvNwQ7KhnGTwYdOB3047MIQ/edit?usp=sharing

<!-- Image: full datapath diagram -->
![Datapath](images/datapath.png)

---

## Specifications

| Feature | Value |
|---|---|
| Architecture | Accumulator, single-cycle |
| Data width | 8 bits |
| Instruction width | 11 bits |
| Program memory | 32 × 11-bit transistor ROM (IMEM) |
| Data memory | None (registers only) |
| Registers | ACC (8-bit), R1–R3 (8-bit), R0 = constant 0 |
| Program counter | 5 bits, +1 per clock, wraps from 31 to 0 |
| ALU operations | ADD, NOR |
| Instructions | 6 (`addi`, `ldi`, `add`, `nor`, `nori`, `st`) |
| Branches | None (the program loops when the PC wraps) |
| Logic family | Resistor-load NMOS (N-channel enhancement-mode MOSFETs plus pull-up resistors) |
| Clock | Single phase; all state updates on the rising edge |
| Reset | `rst` forces PC = 0 |

### Block overview

| Block | Function |
|---|---|
| `PC` | 5-bit register plus incrementer. Loads PC + 1 every rising edge, or 0 when `rst` = 1 |
| `IMEM` | Two-level 5→32 address decoder (2→4 and 3→8 NAND predecoders, then 32 NOR2 gates) driving a transistor storage grid with 11 output columns |
| `RegFile` | R1–R3 (8-bit registers with write enable); R0 reads as 0. One read port, one write port |
| `ALU` | 8-bit ripple-carry adder and 8-bit NOR, selected by `ALUSel` |
| `Mux` (×2) | 8-bit 2:1 muxes: **BSel** (register vs. immediate) and **WBSel** (ALU result vs. operand) |
| `ACC` | 8-bit accumulator register with write enable |
| `control` | Decodes the 3-bit opcode into the 5 control signals |

<!-- Image: Logisim screenshot of main -->
![Logisim main circuit](images/main.png)

---

## Instruction set

### Instructions

| Instruction | Name | Description | Type | Opcode | Hex |
|---|---|---|---|---|---|
| `addi k` | ADD Immediate | ACC = ACC + k | I | `000` | `0x0kk` |
| `ldi k` | LoaD Immediate | ACC = k | I | `001` | `0x1kk` |
| `add rn` | ADD | ACC = ACC + R[n] | R | `010` | `0x20n` |
| `nor rn` | bitwise NOR | ACC = ~(ACC \| R[n]) | R | `011` | `0x30n` |
| `nori k` | bitwise NOR Immediate | ACC = ~(ACC \| k) | I | `100` | `0x4kk` |
| `st rn` | STore | R[n] = ACC | R | `101` | `0x50n` |
| — | unused | does nothing | — | `110`, `111` | — |

`kk` is the 8-bit immediate in hex; `n` is the register number (1–3).

### Instruction formats

```
      10    8 7                     0
  I [ opcode ][        imm[7:0]       ]
  R [ opcode ][ 000000      | rn[1:0] ]
```

- Immediates are 8 bits: unsigned (0–255) or two's complement (−128 to 127); the hardware doesn't distinguish.
- Arithmetic is 8-bit and wraps (255 + 1 = 0).
- There are no branches. The PC counts 0 → 31, then wraps to 0, so the whole program repeats.
- An all-zero word is `addi 0`, a **NOP**. Unused ROM rows need no transistors.

### Pseudoinstructions

| Pseudoinstruction | Description | Translation |
|---|---|---|
| `nop` | do nothing | `addi 0` |
| `clr` | ACC = 0 | `ldi 0` |
| `not` | ACC = ~ACC | `nori 0` |
| `neg` | ACC = −ACC | `nori 0`, `addi 1` |
| `subi k` | ACC = ACC − k | `addi (256 − k)` |
| `mv rn` | ACC = R[n] | `ldi 0`, `add rn` |
| `or rn` | ACC = ACC \| R[n] | `nor rn`, `nori 0` |
| `dbl` | ACC = ACC × 2 | `st r3`, `add r3` ¹ |
| `sub rn` | ACC = ACC − R[n] | `st r3`, `ldi 0`, `nor rn`, `addi 1`, `add r3` ¹ |
| `and rn` | ACC = ACC & R[n] | `nori 0`, `st r3`, `ldi 0`, `nor rn`, `nor r3` ¹ |

¹ Uses R3 as scratch, so R3's old value is lost, and `rn` can't be R3.

### Registers

| Name | Width | Description |
|---|---|---|
| ACC | 8 | Accumulator: the source and destination of every operation; drives the output display |
| R0 | — | Constant 0: reads as 0, writes are ignored |
| R1–R3 | 8 | Storage registers, written only by `st` |
| PC | 5 | Program counter |

### Control signals

| Opcode | Instruction | RegWEn | BSel | ALUSel | WBSel | ACCWEn |
|---|---|---|---|---|---|---|
| `000` | `addi` | 0 | 1 | 0 | 0 | 1 |
| `001` | `ldi` | 0 | 1 | x | 1 | 1 |
| `010` | `add` | 0 | 0 | 0 | 0 | 1 |
| `011` | `nor` | 0 | 0 | 1 | 0 | 1 |
| `100` | `nori` | 0 | 1 | 1 | 0 | 1 |
| `101` | `st` | 1 | x | x | x | 0 |
| `110`–`111` | — | 0 | 0 | 0 | 0 | 0 |

- **BSel:** 0 = register, 1 = immediate
- **ALUSel:** 0 = ADD, 1 = NOR
- **WBSel:** 0 = ALU result, 1 = operand straight into ACC

---

## Opening the project

1. **Install Logisim-evolution.** Download it from the [Logisim-evolution releases page](https://github.com/logisim-evolution/logisim-evolution/releases). Open the latest release and scroll down to **Assets**:
   - macOS (Apple Silicon): the `.dmg` with `aarch64` in its name
   - macOS (Intel): the `.dmg` with `x86_64` in its name
   - Windows: the `.msi`
   - Any OS with Java installed: the `.jar` (run `java -jar <file>.jar`)

   This project was built with **Logisim-evolution v5.1.0**.
2. **macOS only:** if macOS blocks the first launch, go to **System Settings → Privacy & Security** and click **Open Anyway**. On older macOS, right-click the app → **Open** instead.
3. **Clone or download this repo**, then in Logisim go to **File → Open** and choose the `.circ` file.
4. **Double-click `main`** in the circuit list (top left) to view the full CPU. Double-click any block, or open it from the list, to see inside it.
5. **Turn on simulation:** make sure **Simulate → Auto-Propagate** is checked (⌘E / Ctrl+E). If every wire is gray, it's off.

---

## Programming the processor

The program lives in the **IMEM** subcircuit as a grid of transistors. Each of the 32 rows is one instruction, and each of the 11 columns is one bit. **A transistor at a row/column crossing stores a 1; an empty crossing stores a 0.**

### 1. Write the program

Write up to 32 instructions using the instruction set above. Example:

```
ldi 8       # ACC = 8
st r1       # R1 = 8
ldi 40      # ACC = 40
st r2       # R2 = 40
add r1      # ACC = 48
```

### 2. Convert each instruction to binary

Write the 3-bit opcode followed by the 8-bit operand. For R-type instructions, the operand is the register number in the low 2 bits.

| Row | Instruction | Opcode | Operand | Binary (bit 10 → 0) | Hex |
|---|---|---|---|---|---|
| 0 | `ldi 8` | `001` | `00001000` | `001 0000 1000` | `0x108` |
| 1 | `st r1` | `101` | `00000001` | `101 0000 0001` | `0x501` |
| 2 | `ldi 40` | `001` | `00101000` | `001 0010 1000` | `0x128` |
| 3 | `st r2` | `101` | `00000010` | `101 0000 0010` | `0x502` |
| 4 | `add r1` | `010` | `00000001` | `010 0000 0001` | `0x201` |

### 3. Place transistors in IMEM

Open the **IMEM** subcircuit. For every **1 bit** in row *k*, column *j*, place an **N-type Transistor** wired as:

| Transistor pin | Connects to |
|---|---|
| Gate | Row line *k* (decoder output `L`*k*) |
| Source | **Ground** |
| Drain | Column line *j* |

Leave every **0 bit** empty. Example: row 0 = `ldi 8` = `001 0000 1000` has 1s in bits 8 and 3, so row 0 gets two transistors, one on column 8 and one on column 3.

**Rules:**
- **Every transistor needs its source on Ground.** A transistor with a floating source can't pull its column low, so that bit reads as 0.
- **Wires that cross without a dot are not connected.** Branch off the row line to the gate and off the column line to the drain; don't end a row wire on a column wire.
- **Unused rows stay empty.** An empty row reads as `0x000` = `addi 0` (NOP).
- **To clear the program,** delete the transistors from the rows you want to empty.

Each column has a pull-up at the top and an inverter at the bottom. When row *k* is selected, its transistors pull their columns low, and the inverters turn those into 1s. The 11 column outputs are combined into the `inst` bus.

<!-- Image: IMEM grid with transistors placed -->
![IMEM grid](images/IMEM1.png)
![IMEM grid](images/IMEM2.png)

---

## Running a program

1. **Reset:** set `rst` = 1, then pulse the clock once (0 → 1 → 0). This loads PC = 0 and clears the undefined startup state.
2. **Set `rst` = 0.**
3. **Step the clock.** Each rising edge executes one instruction. Either poke the `clk` input with the hand tool (0 → 1 → 0), or, if `clk` is a Clock component, use **Simulate → Manual Tick Full Cycle**.
4. **Read the result** on the ACC output display.

The example program above should end with **ACC = 48** (`0011 0000`). After the last instruction, the empty rows act as NOPs, so ACC holds 48 until the PC wraps to 0 and the program restarts.

### Bit test program

This program checks every ROM column and every ALU bit:

| Instruction | Hex | Expected ACC |
|---|---|---|
| `ldi 255` | `0x1FF` | `11111111` |
| `nori 0` | `0x400` | `00000000` |
| `ldi 170` | `0x1AA` | `10101010` |
| `ldi 85` | `0x155` | `01010101` |
| `addi 1` | `0x001` | `01010110` |
| `ldi 255` | `0x1FF` | `11111111` |
| `addi 1` | `0x001` | `00000000` |

If a value comes out wrong, compare it bit by bit with the expected value. That points to the ROM column or ALU bit slice to check.

---

## Troubleshooting

| Symptom | Likely cause |
|---|---|
| Every wire is gray | **Simulate → Auto-Propagate** is off |
| Wires show **U** or red **E** at startup | Registers start undefined. Run the reset sequence |
| A specific bit always reads 0 for one instruction | A missing transistor, or a transistor without its Ground connection, in that IMEM row/column |
| Red wire between two components | Two outputs are driving the same wire, e.g. an input pin used where an output pin should be |
| PC counts continuously without clocking | A transparent latch or missing flip-flop in the PC loop |
| Logisim reports an oscillation | **Simulate → Reset Simulation**, then run the reset sequence |

---

## Design notes

- **NMOS logic:** every gate uses NMOS transistors to pull its output to 0 and a pull resistor to pull it to 1. NOR = transistors in parallel, NAND = transistors in series.
- **Registers:** master-slave D flip-flops (two NAND-based D latches with opposite enables). Write enable uses a 2:1 mux that reloads Q, rather than a gated clock, to avoid false clock edges in hardware.
- **Breadboard target:** the same netlist maps onto 2N7000 MOSFETs and 10 kΩ pull-up resistors. Logisim doesn't model analog effects (slow rising edges through pull-ups, weak 1s through pass transistors), so a working simulation is necessary but not sufficient for hardware.
