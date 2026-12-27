# Digital Design Labs

Course labs in VHDL and Verilog from the B.Sc. in Electrical and Electronics Engineering, Lev Academic Center (JCT).
Team work by **Yossi Brim and Elad Asbag**.

## Traffic light controller (VHDL, Basys 3)

`traffic-light/` - four modules: a 1 Hz time base from the 100 MHz clock, two interval counters, a four-state Moore FSM and a structural top level. All registers run on one clock and advance on a clock-enable pulse.

In simulation the FSM cycles through its four states in order. The long states last 11 ticks and the short ones 3: the 10-tick and 2-tick counters plus one tick, because the terminal count is registered.

## DES initial permutation (Verilog)

`des-permutation/` - the initial permutation of the DES cipher and its inverse, as pure wiring. The testbench chains the two and checks that the input comes back unchanged.

The permutation of `0123456789ABCDEF` gives `CC00CCFFF0AAF0AA`, the known DES result, and 1,000 random inputs were restored correctly.

## See also

Our final project: [fall-detection-fpga](https://github.com/EladJose/fall-detection-fpga)
