- [wp00_param.w00p](../blob/master/010%20Templates/w00p.bt)
- [wp01_param.w01p](../blob/master/010%20Templates/w01p.bt)
- [wp02_param.w02p](../blob/master/010%20Templates/w02p.bt)
- [wp03_param.w03p](../blob/master/010%20Templates/w03p.bt)
- [wp04_param.w04p](../blob/master/010%20Templates/w04p.bt)
- [wp05_param.w05p](../blob/master/010%20Templates/w05p.bt)
- [wp06_param.w06p](../blob/master/010%20Templates/w06p.bt)
- [wp07_param.w07p](../blob/master/010%20Templates/w07p.bt)
- [wp08_param.w08p](../blob/master/010%20Templates/w08p.bt)
- [wp09_param.w09p](../blob/master/010%20Templates/w09p.bt)
- [wp10_param.w10p](../blob/master/010%20Templates/w10p.bt)
- [wp11_param.w11p](../blob/master/010%20Templates/w11p.bt)
- [wp12_param.w12p](../blob/master/010%20Templates/w12p.bt)

[[Which wp{num} is which weapon?|Which wp{num} is which weapon]]

***

`hm\wp\wp{num}\wp{num}_param.w{num}p`

***

Most of the fields are unknown. A large section of each weapon param files is shared amongst all of them. The rest of the files are weapon specific params.

`Speed Rate` In `Action Params`: This refers to how fast it moves you in the air. It does NOT speed up moves in general.

w09p
---
1: Savage Axe Duration (Elemental Phial)<br>
2: Savage Axe Duration Multiplier (Impact Phial)<br>

The duration of the Savage Axe is determined by the first entry. This is the duration if you are using an Element Phial, and if you are using an Impact Phial there is probably a correction here with a value that goes into the second entry.<br>
By default, the value of the first entry is the duration of the element (18s), but the duration of the impact is divided by the value of the second entry. (18s/1.5=12s)<br>
A value of 1 for the first entry would give the same savage duration for either bottle, and a decimal point would likely increase the duration of the impact Phial even further.<br>
-- dudou (Edited by Greg)