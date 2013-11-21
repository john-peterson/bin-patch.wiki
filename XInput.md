## Vibration

### Reference

This information is referenced in

* http://forums.steampowered.com/forums/showthread.php?t=1288744
* http://forums.anandtech.com/showthread.php?t=2230961
* http://answers.microsoft.com/en-us/windows/forum/windows_xp-gaming/how-to-disable-force-feedback-in-xbox-360-wireless/6e1e6c86-ee6d-e011-8dfc-68b599b31bf5




### Files

The patched xinput*.dll are in the topic [Home > Files](https://github.com/john-peterson/bin-patch/wiki#files)





### Usage

Use the patched xinput*.dll instead of %WinDir%\System32\xinput*.dll by

* placing it in the same folder as the game exe (f.e. Blur.exe)

* placing it in a %PATH% folder with higher priority than %WinDir%\System32

* overwriting %WinDir%\System32\xinput*.dll




### Reason

The purpose of the xinput*.dll patches is

* disable vibration


This is useful because

* the Xbox gamepad software don't have an option to disable vibration

* the games in the topic "Games" don't have an option to disable vibration

* for users that never use vibration it's easier than disabling vibration in the game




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