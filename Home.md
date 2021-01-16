Welcome to the CAGE wiki!

## Biasing Steps
1. verify HV interlock is off
2. verify initial ramp speed is 2 V/s
3. gui running, oscilloscope running

HV bias values: 
* @ 2 V/sec ramp -- 5, 10, 50, 100, 200
* @ 5 V/sec ramp -- 400, 700, 1100, 1600, 2200, 2600, 2700

Change ramp on the cage pi with $ dragonfly set cage_hv_rup [2, 5] -b mjcenpa

## Running the motors

### Motor safety checklist
Important things to remember to avoid accidents:

1. Top-hat must always be lifted and lift interlock switch engaged before any motor movements. 
2. Linear stage should always be centered before using the rotary motor. 
3. Source motor should always be zeroed before rotating using the rotary motor. This is because the thumbscrews and detector posts holding the ring aren’t flush with the top of the ring and you can potentially run the collimator into them.