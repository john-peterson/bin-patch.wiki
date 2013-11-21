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