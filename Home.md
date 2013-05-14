### Apply .dif

Apply a .dif with

	idadif.py xinput1_3.dll xinput1_3.dif

### Frequently written memory

#### Problem

Some values are written often by the program, and read immediately after they are written, f.e. the position in a racing game.

#### Solution

Patch the position update function. This is done in

	daytona2
	scud
	srally2

This is easier in an emulator that allow memory breakpoints, f.e. model3emu, because that allow finding the function.

In ArtMoney setting "Options → General → Freeze time" to the lowest value "1 ms" work (because it's often enough to write the memory between the time the program write and read it on finish), f.e. in srally2
	