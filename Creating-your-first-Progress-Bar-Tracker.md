In this tutorial I will show how to create a Progress Bar Tracker on an example of Stagger
# 
Click on the "Create New" button and then select Progress Bar type

![](https://i.imgur.com/qJ7Kivn.png)

Fill in the information, give the tracker a name, add ID to track, set the target as "Current Target" and type as "Get Effect Duration" or "Get Effect Duration only your cast" if you want it to only track Stagger applied by you, set height, width, color and displayed text

![](https://i.imgur.com/rm2eJHZ.png)

Your tracker should now look like this

![](https://i.imgur.com/FUxDNJf.png)
![](https://i.imgur.com/LC0qqh6.png)

Let's now add some conditions to it

We'll make it so the tracker has different color based on amount of Stagger stacks applied

Set first condition to change bar color to yellow when 2 stacks are applied

![](https://i.imgur.com/XWV87wd.png)

And second condition to change bar color to green when 3 stacks are applied

![](https://i.imgur.com/ZX23ysO.png)

Your tracker should now look like this

![](https://i.imgur.com/hiZ1ZrK.png)
![](https://i.imgur.com/fvLvFWt.png)
![](https://i.imgur.com/4EpaFEA.png)

Import string:
$$Sload&$$Snever&$Bfalse&$SitemSets&$&$Sskills&$&$Sclass&$SAny&$SinCombat&$Bfalse&$Szones&$&$Srole&$N0&&$StextColor&$$N1&$N1&$N2&$N1&$N3&$N1&$N4&$N1&&$SanchorToGroupMember&$Btrue&$SfontWeight&$Sthick-outline&$Scurrent&$N0&$Sicon&$S/esoui/art/icons/ability_dragonknight_013_a.dds&$Sparent&$SHT_Trackers&$Sname&$SStagger&$Sconditions&$$N1&$$Sarg1&$SStacks&$Sarg2&$N2&$Soperator&$S==&$Sresult&$SSet Bar Color&$SresultArguments&$$N1&$N1&$N2&$N0.94117647409439&$N3&$N0&$N4&$N1&&&$N2&$$Sarg1&$SStacks&$Sarg2&$N3&$Soperator&$S==&$Sresult&$SSet Bar Color&$SresultArguments&$$N1&$N0&$N2&$N1&$N3&$N0.094117648899555&$N4&$N1&&&&$Sevents&$$N1&$$Sargument1&$N0&$Stype&$SGet Effect Duration&&&$SxOffset&$N473.14288330078&$SoutlineColor&$$N1&$N0&$N2&$N0&$N3&$N0&$N4&$N1&&$Stype&$SProgress Bar&$Stimer2&$Btrue&$StargetNumber&$N2&$Starget&$SCurrent Target&$Stimer1&$Btrue&$Schildren&$&$ShideIcon&$Bfalse&$Sstacks&$$SSaint Olms the Just&$N3&$SOrdinated Protector&$N3&$SSaint Llothis the Pious&$N1&$STarget Bone Goliath, Reanimated&$N3&&$SyOffset&$N524.57141113281&$StimeColor&$$N1&$N1&$N2&$N1&$N3&$N1&$N4&$N1&&$SexpiresAt&$$SSaint Olms the Just&$N4818.3452148438&$SOrdinated Protector&$N4908.3149414063&$SSaint Llothis the Pious&$N4906.216796875&$STarget Bone Goliath, Reanimated&$N6007.7719726563&&$StextAlignment&$N1&$Sduration&$$SSaint Olms the Just&$N5.9961923437504&$SOrdinated Protector&$N5.9929331062503&$SSaint Llothis the Pious&$N5.9903004750004&$STarget Bone Goliath, Reanimated&$N5.9918404562504&&$SIDs&$$N1&$N134336&&$Stext&$SStagger&$Sfont&$SBOLD_FONT&$Sinverse&$Bfalse&$SstacksColor&$$N1&$N1&$N2&$N1&$N3&$N1&$N4&$N1&&$SsizeX&$N210&$SsizeY&$N30&$Sshow&$Btrue&$SbackgroundColor&$$N1&$N0&$N2&$N0&$N3&$N0&$N4&$N0.4&&$SbarColor&$$N1&$N1&$N2&$N0.015686275437474&$N3&$N0&$N4&$N1&&$Smax&$N0&$Sdecimals&$N1&$SoutlineThickness&$N2&$SfontSize&$N16&&