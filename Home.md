#### Apply `.dif`

	idadif.py xinput1_3.dll xinput1_3.dif

#### Settings
	
Some patches write to memory that is constantly overwritten by the program (by a function that hasn't been located or hasn't been patched because of complexity), f.e. a position calculator in a racing game. These patches require a low value for `Options -> General -> Freeze time` in `ArtMoney`, it can be as low as `1 ms` without a noticeable performance impact.