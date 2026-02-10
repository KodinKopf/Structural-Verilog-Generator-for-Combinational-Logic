# Structural Verilog Generator Script for Combinational Logic
## Created by Peter DiSanto (pkd442)

### Overview:
The Structural Verilog Generator Script (SVGS) for Combinational Logic is a python program
that takes in a truthtable and additonal information relevant to the logic expression(input number/name, output number/name) in the form of a **.in file** and converts 
the simplfiied sum-of-products equation into fully-compilable structural verilog, which is compatible with the libraries provided in ECE382N.19. The verilog is written to a new file, which the user has control of naming.

### How to use:
First: Create a fresh, new directory!!!! Then cd into that directory
```
mkdir new_directory
cd new_directory
```

**Also: make sure you have python downloaded and usable on your machine** 

List of files in new_directory needed for use:
- **comb_log_gen.py** : master script, what actually does the verilog conversion and file writing 
- **truth_table.in** : arbitrary truth table (example shown below) which will be converted to structural verilog
- **espresso.linux** : UC Berkeley's SOP simplifying tool, have executable in the same directory as master script and .in file  (the executable can be found under problem set 2 or on UC Berkeley's website for espresso)

**Once all of these modules are in your desired directory** the following command can be run to execute SVGS
```
python3 comb_log_gen.py truth_table.in truth_table.v
```
**Truth_table.v** is the name of the verilog file where the generated structural verilog will be dumped into, creating a compilable and integratable module ready at the user's disposal. **The naming for the .in and .v files are fully up to the user**

### What to expect:
Once the above command is run with a correct directory setup, if you are using a linux-based machine with a viewable terminal, there should be an ouput saying **"Wrote Verilog to truth_table.v"** and a new file in your directory called **"Truth_table.v"**

### Troubleshooting and Reminders:
If there is a compilation issue, make sure all files are within the same directory.
Make sure you also have python, specifically python3, downloaded on your machine

If both of these requirements are met and the script still will not run, then check the espresso tool individually
using commands like
```
espresso.linux truth_table.in
```
or 
```
espresso.linux -o eqntott truth_table.in
```
in order to check if the espresso executable works correctly. 
If there are no or unintelligble outputs, then make sure you have the correct/updated espresso tool

If you encounter any run-time/generation errors, please contact the SVGS service team @ **+1 617-448-4817**

### Truth_table.in example: 2x4 Decoder (dec.in)
```
.i 2
.o 4
.ilb in[1] in[0] 
.ob out[0] out[1] out[2] out[3] 

00 1000
01 0100
10 0010
11 0001
```

### Thank you and Happy Verilogging
