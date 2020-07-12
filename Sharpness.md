 - ### [kireaji.kire](../blob/master/010%20Templates/kire.bt)

***

- The 'Sharpness' column in wp_dat is a reference to the row number in this file.
- All values range from 0-400.
- All values overlap on the bar, from right->left. Meaning purple has the lowest priority, and red the highest.
- You want to stagger your values with the right values being higher and going down as you go left.

If purple was 400, white was 350, and so on going down by 50 each time, ending with red at 150, this results in a visible & usable in game bar of:<br>
150 red, 50 orange, 50 yellow, 50 green, 50 blue, 50 white, 50 purple.

"Sharpness Amount" in weapon files, can be used to cut-off the right side of the bar.<br>
This doesn't change the actual underlying sharpness in any way.<br>
When you use handicraft in game, it uncovers a portion of the bar restoring what the "Sharpness Amount" hid.