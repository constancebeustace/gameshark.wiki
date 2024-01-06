<details><summary>misc</summary>
Joker command -- D005E1C0 ????<br>
chain timing always perfect -- 8011261C 0002<br>
zero risk -- 3011FA60 0000<br>
unlock all teleports locations<br>
50002401 0000<br>
300616EE 0001<br>
Infinite HP<br>
8011FA5A 03E7<br>
8011FA58 03E7<br>
Infinite MP<br>
8011FA5C 03E7<br>
8011FA5E 03E7<br>
Max Strength<br>
D011FA2E 8011<br>
8011FA64 03E7<br>
Max Intelligence<br>
D011FA2E 8011<br>
8011FA68 03E7<br>
Max Agility<br>
D011FA2E 8011<br>
8011FA6 03E7<br>
Complete Monster Encyclopaedia<br>
50001602 0000<br>
8005FF3C FFFF<br>
DEBUG ROOM (press L1L2R1R2)<br>
D005E1C0 000F<br>
800F1A48 0002<br>
D005E1C0 000F<br>
800F1AB0 00FA<br>
MOON JUMP (press Square)<br>
D005E1C0 0080<br>
801203C2 FDF9<br>
MOON JUMP LUNAR DESCENT
D005E238 0082<br>
801203C2 FBFC<br>
D305E238 0999<br>
801203DA FFFF<br>
Learn Battle Abilities<br>
80060062 FFFF<br>
"Secret Code"<br>
300F9891 0047<br>
300F9892 0053<br>
50000301 0000<br>
300F9893 0043<br>
Speed Mode<br>
D001F8BC FFE9<br>
8001FE8C 0001<br>
Walk Thru Walls<br>
D00A5720 000F<br>
800A5722 2400<br>
D00A5970 000D<br>
800A5972 1000<br>
D00A59D4 0005<br>
800A59D6 2400<br>
D00A59DC 000A<br>
800A59DE 1000<br>
D00A5B84 0012<br>
800A5B86 1000<br>
D00A5C44 0006<br>
800A5C46 1000<br>
D00A5DDC 018C<br>
800A5DDE 1000<br>
D00A6514 0036<br>
800A6516 2400<br>
D00A70AC F448<br>
800A70AE 2400<br>
D00A7530 0060<br>
800A7532 1000<br>
</details>

<details>
<summary>Blade inventory slot 1 - values are for Hagane HoL</summary>
...each blade slot is 0x2C / 44 bytes in side, 16 blade slots
300603E8 0046 name of blade and description<br>
300603EA 0044 weapon graphic<br>
800603EB 0007 blade class <details><summary>codes</summary>
01 Dagger<br> 02 Sword<br> 03 2HSword<br> 04 AxeMace<br> 05 2HAxe<br> 06 Staff<br> 07 2HMace<br> 08 Polearm<br> 09 Bow</details>
800603EC 3A98 DP (150, 3A98==15000)<br>
800603EE 003C PP (60, 3C==60)<br>
300603F4 0024 Strength<br>
300603F5 0002 Int<br>
300603F6 00F8 Agl<br>
300603F7 0001 blade risk<br>
300603F8 0001 blade attack type <details><summary>codes</summary>
01 Blunt<br> 02 Edged<br> 03 Pierce</details>
800603FC 0707<br>
300603FE 0007 blade range<br>
30060410 0005 Material Type <details><summary>codes</summary>
01 Wood<br> 02 Leather<br> 03 Bronze<br> 04 Iron<br>05 Hagane<br>06 Silver<br>07 Damascus<br> </details>
30060408 0064 begin affinities<br>
30060409 0064<br>
3006040A 0064<br>
3006040B 0064<br>
3006040C 0064<br>
3006040D 0064<br>
3006040E 0064<br>
30060400 0064<br>
30060401 0064<br>
30060402 0064<br>
30060403 0064<br>
30060404 0064<br>
30060405 0064<br>
</details>

<details><summary>drop codes</summary>
Always Drop Weapons (beware the Nothing, it seems to disrupt inventory)<br>
8006BB48 0000<br>
8006BB4A 0000<br>

Always Drop Shields(beware the Nothing, it seems to disrupt inventory)<br>
8006BC28 0000<br>
8006BC2A 0000<br>

Armor is tough, because only two items drop from the five classes of armor<br>
This will drop gloves (or nothing, avoid)<br>
8006BD44 0000<br>
8006BD46 0000<br>

I THINK This code will drop body armor, IF a glove drops (I think, need to test more)<br>
3006BD44 0000<br>
8006BD46 0000<br>
This at least doubles the amount of armor dropped when a glove drops

TBD: accessories, legs

Always Items, kinda(beware the Nothing, it seems to disrupt inventory)<br>
8006BC28 0000<br>
8006BC2A 0000<br>

Drop everything<br>
8006BB48 0000<br>
8006BB4A 0000<br>
8006BC28 0000<br>
8006BC2A 0000<br>
8006BCDC 0000<br>
8006BCDE 0000<br>
8006BD44 0000<br>
8006BD46 0000<br>

</details>


<details><summary>Weapon Usage/Experience</summary>
Axe Mace 8005FEBC FFFF<br>
Crossbow 8005FEC6 FFFF<br>
Dagger 8005FEB6 FFFF<br>
Great Axe 8005FEBE FFFF<br>
Great Sword 8005FEBA FFFF<br>
Heavy Mace 8005FEC2 FFFF<br>
Polearm 8005FEC4 FFFF<br>
Staff 8005FEC0 FFFF<br>
Sword 8005FEB8 FFFF<br>
Unarmed 8005FEB4 FFFF<br>
</details>

