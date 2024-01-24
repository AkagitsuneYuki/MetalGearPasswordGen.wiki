If you don't know, _that_ password is one of, if not the most well-known passwords for _Metal Gear_. The password puts the player at the end of the game before CaTaffy without any equipment. The password is very easy to remember and rather... provocative, to say the least.

So what is the password? And why haven't I said it yet?

Well, the password is "FUCK ME" followed by ones. Seriously.

```
FUCKM E1111
11111 11111
11111
```

_This_ is a valid password.

What makes it great is not only that it spells out the F-word, but the phrase perfectly describes the situation that it puts the player into. "Fuck me," okay. Here's the final boss, but you don't have any weapons to fight him with. Good fucking luck, asshole.

This password is so well known that in the _Metal Gear Solid: Master Collection_, it's the only password that Konami blacklisted, despite passing all of the validity checks in the password system. Other profane passwords work, just not this one.

# Decoding the Password
## Bit Decoding
As we've already seen in the [basics](https://github.com/AkagitsuneYuki/MetalGearPasswordGen/wiki/Basics-of-Password-Generation) page, the character '1' represents zero when converted to decimal, so we'll ignore those bits, except for the checksum character.

When converting the characters `FUCKM E` to their binary values, we get `01011 11010 01000 10000 10010 01010`.

When checking the bits against the table table, we see that the password does the following:
* The Supercomputer, Tank, Bull Tank, and Twin Shot have been defeated,
* Snake's rank is set to 3,
* Snake has obtained the Missile
* Prisoners number 1, 6, 9, 12, and 14 have been rescued.

No other bosses have been defeated; Snake has no other weapons or any equipment; despite having the Missile, he has no ammo for it; and with the Supercomputer being defeated, Snake will start at the end of the game with the countdown going but with no way to defeat CaTaffy (as far as I can tell, you can't punch him to death).

Despite the scenario being impossible to achieve through normal gameplay (especially with Snake's cigs being missing from his equipment), the scenario fits all of the special rules defined by the password system. All that's left is the checksum.