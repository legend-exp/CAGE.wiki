Welcome to the CAGE wiki!

## Biasing Steps
1. verify HV interlock is off
2. verify initial ramp speed is 2 V/s
3. gui running, oscilloscope running

HV bias values: 
* @ 2 V/sec ramp -- 5, 10, 50, 100, 200
* @ 5 V/sec ramp -- 400, 700, 1100, 1600, 2200, 2600, 2700

Change ramp on the cage pi with $ dragonfly set cage_hv_rup [2, 5] -b mjcenpa

## Slow Controls GUI

* open a terminal on mjcenp
* cd /software/cage/gui
* python cage_control.py

## Running the motors

### Motor safety checklist
Important things to remember to avoid accidents:

1. Top-hat must always be lifted and lift interlock switch engaged before any motor movements. 
2. Linear stage should always be centered before using the rotary motor. 
3. Source motor should always be zeroed before rotating using the rotary motor. This is because the thumbscrews and detector posts holding the ring aren’t flush with the top of the ring and you can potentially run the collimator into them.

### Motor movement software and status check

* open a terminal on mjcenp
* cd /software/cage/motors

To find IP addresses, location of history, other relevant info:
* python3 motor_movement.py --config

Check the status and recent history, make sure it makes sense relative to where you think you are:
* python3 motor_movement.py --help

You may need to widen the terminal to see all the columns. It seems that when the source motor is zeroed, it writes 2 lines of output (maybe at the start and end of the move? will be investigated.)

Also open the GalilTools program (in dock, or find with spotlight)


### Moving the motors

python3 motor_movement.py --center source

python3 motor_movement.py --zero source  

verify limit switch is tapped (galiltools line 170).  

this respects rule 1

python3 motor_movement.py --move linear 20

don't need to center first since we're not doing a scan

python3 motor_movement.py --zero linear

verify reverse limit switch is activated

python3 motor_movement.py --center linear

​this is new, respecting rule 2

python3 motor_movement.py --move rotary -180

​pressure didn't spike significantly (3.4e-8 mbar --> 3.6 e-8 mbar)

python3 motor_movement.py --zero rotary

