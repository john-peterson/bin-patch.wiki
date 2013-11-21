## Vibration

### Reason

The purpose of the xinput*.dll patches is

* disable vibration


This is useful because

* the Xbox gamepad softare don't have an option to disable vibration

* the games in the topic "Games" don't have an option to disable vibration

* for users that never use vibration it's an easy way to disable vibration




### Games

These games don't have an option to disable vibration

* Blur
* Need for Speed Rivals




### Software

The patches are created in IDA with

* IDA View: find a patch location
* Hex View: placed next to IDA View to show the instruction data that should be changed
* Edit > Patch program: change code
* Produce file > Create DIF file...: create .dif file that can be used with idadif.py to apply the change




### XInput

Vibration is enabled by calling

	DWORD __stdcall XInputSetState(DWORD dwUserIndex, XINPUT_VIBRATION *pVibration)
	
	
	

### xinput1_3.dll

This jump if vibration should be enabled

	loc_402CCC:
	cmp     dword ptr [ebp+pVibration], 0
	jnz     short loc_402D1B
	
Removing the jump mean that vibration is never enabled




### XInput9_1_0.dll

This jump if vibration should be enabled

	loc_10001B33:
	cmp     dword ptr [ebp+pVibration], 0
	jnz     short loc_10001B94