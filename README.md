# vlsi
## Project overview
This project implements a decimal (0–9) counter using Verilog HDL. A clock divider creates a slow clock-enable pulse, a 4-bit decade counter advances from 0 to 9 and rolls over to 0, and a BCD-to-seven-segment decoder displays the current digit.

## Block diagram

```text
       FPGA clock
           |
           v
    +--------------+
    | Clock Divider|---- tick / enable
    +--------------+          |
                              v
                       +--------------+
                       | 4-bit Decade |
                       |   Counter    |
                       +--------------+
                              | BCD[3:0]
                              v
                       +--------------+
                       | Seven-Segment|
                       |   Decoder    |
                       +--------------+
                              | seg[6:0]
                              v
                       Seven-segment display
```

## Files

- `rtl/clock_divider.v` — creates a one-cycle enable pulse.
- `rtl/decade_counter.v` — counts from 0 to 9 and wraps to 0.
- `rtl/seven_segment_decoder.v` — converts BCD digits to segment outputs.
- `rtl/top_module.v` — connects all design blocks.
- `sim/tb_top_module.v` — testbench for simulation.

## Interface and assumptions

- HDL: Verilog
- Clock: default 50 MHz (change `CLK_FREQ_HZ` for your FPGA board).
- Reset: active-high, asynchronous.
- Display: one digit, common-anode / active-low segment outputs.
- Segment order: `seg[6:0] = {a,b,c,d,e,f,g}`.
- No decimal-point or digit-select signal is included.

For a common-cathode display, invert the decoder outputs (or adapt the output polarity to your board). Check your FPGA board's manual for the actual segment pin order and polarity.

## Counting speed

The counter advances once every `CLK_FREQ_HZ` input clock cycles. For example, with a 50 MHz FPGA clock and `CLK_FREQ_HZ = 50_000_000`, it advances once per second.

If your board uses a different clock frequency, change the parameter in the top-level module instantiation or project settings.

## Simulation

Using Icarus Verilog:

```bash
iverilog -g2012 -o counter_sim \
  rtl/clock_divider.v \
  rtl/decade_counter.v \
  rtl/seven_segment_decoder.v \
  rtl/top_module.v \
  sim/tb_top_module.v

vvp counter_sim
```

The testbench uses a divider value of 4 to quickly verify the sequence 0, 1, 2, ... 9, 0.

## Expected result

The display cycles through:

`0 → 1 → 2 → 3 → 4 → 5 → 6 → 7 → 8 → 9 → 0 → ...`

## GitHub upload

1. Create a new GitHub repository.
2. Name it `0-9-seven-segment-counter`.
3. Upload the `rtl` folder, `sim` folder, and `README.md`.
4. Add your FPGA board's pin-constraint file if required by your toolchain.

## Important hardware note

The top module provides the seven segment signals only. You must assign the FPGA pins in your board's constraint file, and confirm the board's display polarity and segment order before programming the FPGA.
