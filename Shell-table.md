The Shell Table dictates the recoil and reload of every single light bowgun and heavy bowgun in the game. Each bowgun has their own specific shell id. You can find the shell id by opening the hbg.wp_dat or lbg.wp_dat, then finding the bowgun you want to change. On that row, you'll find the shell id and take note of it. For example, the Crimson Kadachi Lion II HBG uses the shell id `117`. You then can open the shell table and find the specific shell id.

After locating the shell id you wish to edit, you can change the recoil, reload, and magazine size of each ammo type. Any ammo type with a `0`(zero) for the mag size will not be used by the bowgun. 

Recoil and Reload values may be denoted with a value at the end, starting with an `M`. The `M` refers to bowgun custom modification. The numbers following lets you know how many modification slots are required to lower the value. For example, `20 - Normal (Recoil +3) M2.3`. The `2.3` means that the recoil will lower to Normal +2 with two total recoil modification slots and lower to Normal +1 three total recoil modification slots. Recoil and reload values without the `M` value at the end cannot be lowered through the use of bowgun modifications.

**Notes:**
* All light bowguns and heavy bowguns both can use all ammo types present in the game.
* Cluster recoils can only be used with cluster ammo on the HBG. It lacks the animation for LBG and will not fire at all when used with any other ammo type.
