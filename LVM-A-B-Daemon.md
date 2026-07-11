# Warning from Arvor Wiki : This is Section is for an Ongoing Development Feature. some things can change or even get deleted. Sorry for That.

LVMABD,Lvm a/b Daemon,Logical Volume A/B Daemon or lvmab,is the A/B Implementation for Arvor Linux.
It haves a daemon that automatically creates a snapshot in boot named (root volume)_b (arvor's case:root_b),if after the snapshot is created,and you reboot,and a kernel panic occours,it automatically merges the system into root_b,if even root_b fails,it tests with other snapshots.