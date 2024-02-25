If you didn't know, _that_ password is one of, if not the most well-known passwords for _Metal Gear_. The password puts the player at the end of the game before CaTaffy without any equipment. The password is easy to remember and rather... provocative, to say the least.

So, what is the password? And why haven't I said it yet?

Well, the password is "FUCK ME" followed by ones. Seriously.

```
FUCKM E1111
11111 11111
11111
```

_This_ is a valid password.

What makes it great isn't just that it spells out the F-word, but the phrase perfectly describes the situation it puts the player into. "Fuck me," you say? Okay. Here's the final boss, but you don't have any weapons to fight him. Good fucking luck, asshole.

This password is so well known that in the _Metal Gear Solid: Master Collection_, it's the only password Konami blacklisted, despite passing all of the validity checks in the password system. Other profane passwords work, just not this one.

# Decoding the Password
## Bit Decoding
As we've already seen in the [basics](https://github.com/AkagitsuneYuki/MetalGearPasswordGen/wiki/Basics-of-Password-Generation) page, the character '1' represents zero when converted to decimal, so we'll ignore those bits, except for the checksum character.

When converting the characters `FUCKM E` to their binary values, we get `01011 11010 01000 10000 10010 01010`.

When checking the bits against the conversion table, we see that the password does the following:
* The Supercomputer, Tank, Bull Tank, and Twin Shot have been defeated,
* Snake's rank is set to 3,
* Snake has obtained the Missile
* Prisoners numbered 1, 6, 9, 12, and 14 have been rescued.

No other bosses have been defeated; Snake has no other weapons or any equipment; despite having the Missile, he has no ammo for it; and with the Supercomputer being defeated, Snake will start at the end of the game with the countdown going but with no way to defeat CaTaffy (as far as I can tell, you can't punch him to death).

Despite the scenario being impossible to achieve through normal gameplay (especially with Snake's cigs being missing from his equipment), the scenario fits all of the special rules defined by the password system. All that's left is the checksum.

## The Checksum
The [checksum algorithm](https://github.com/AkagitsuneYuki/MetalGearPasswordGen/wiki/Basics-of-Password-Generation#the-checksum) is rather simple. To summarize, it adds all the password bytes converted to numbers, plus one if the addition surpasses 255, and an extra 7.

We already know that the character '1' is converted to zero and that the rest of the password is `01011 11010 01000 10000 10010 01010` in binary. When converting their binary representations to decimal, we get 11, 26, 8, 16, 18, and 10. Add them up, plus 7, and we get 96.

The last step of the checksum is to use the _[AND](https://en.wikipedia.org/wiki/Bitwise_operation#AND)_ operation between the sum and 31, essentially converting it to a number between 0 and 31 inclusive.

The operation looks like this:
```
    0110 0000 (96)
AND 0001 1111 (31)
------------------
  = 0000 0000 (0)
```
In this case, the checksum returns zero, which gets converted back to '1' when encoding the password.

That's why the password has so many ones. The sum of the letters in the password plus 7 happens to be a number that shares no bits with 31 in binary. How cool is that?!