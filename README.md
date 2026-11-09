# CPU

A CPU built in [Logisim-evolution](https://github.com/logisim-evolution/logisim-evolution), with its own 24-bit instruction set: 20 opcodes covering memory access, a 12-operation ALU, jumps and conditional branches, Arduino-style GPIO control, and a timer interrupt.

## Running it

Open `CPUcirc.circ` in Logisim-evolution 3.8.0 or later.

## Instruction format

- Every instruction is 24 bits. The first 5 bits are the opcode.
- Not every instruction uses all 24 bits; the unused bits are filled with zeros on the right.
- Instructions are stored in ROM.
- GPIO drives 8 output LEDs that show the value on each pin: when a pin's mode is 1 the LED shows the value we wrote, when it is 0 it shows the incoming signal.

## Instruction set

1. **00000 – LOAD**  
   Takes a RAM address and loads the value stored there into a register.  
   Example: `00000` (opcode) `001` (register address) `00000000` (RAM address)

2. **00001 – LOADI**  
   Loads an immediate value into a register.  
   Example: `00001` (opcode) `000` (register address) `0000000000000000` (immediate)

3. **00010 – STORE**  
   Writes a register's value to RAM.  
   Example: `00010` (opcode) `000` (register address) `00000000` (RAM address)

4. **00011–01110 – ALU operations**  
   add, subtract, multiply, right shift, division, left shift, NOT, AND, OR, NAND, XOR, NOR.  
   Example: `00011` (opcode, add) `000` (destination register: where operand1 + operand2 is written) `000` (register holding operand1) `000` (register holding operand2)

5. **01111 – JUMP**  
   Jumps to a ROM address.  
   Example: `01111` (opcode) `00000000` (ROM address to jump to)

6. **10000 – BRNE**  
   Jumps to the given line if the two values are not equal.  
   Example: `10000` (opcode) `000` (register address 1) `000` (register address 2) `00000000` (jump address)

7. **10001 – BREQ**  
   Jumps to the given line if the two values are equal.  
   Example: `10001` (opcode) `000` (register address 1) `000` (register address 2) `00000000` (jump address)

8. **10010 – Set pin mode**  
   Works like `pinMode` on Arduino.  
   1 = output (the LED shows the value written by an instruction)  
   0 = input (the LED shows the incoming signal directly)  
   Example: `10011` (opcode) `000` (pin address) `000` (register whose bit 0 supplies the value)

9. **10100 – Write pin**  
   Works like `digitalWrite` on Arduino: if the pin's mode is 1, the LED shows the value given by this instruction.  
   Example: `10100` (opcode) `000` (pin address) `000` (register whose bit 0 supplies the value)

## Timer

- On an interrupt, a separate 4-address ROM runs. The instruction at its first address is never executed; the other three are.
- The main program pauses while that ROM runs and resumes when it finishes.
