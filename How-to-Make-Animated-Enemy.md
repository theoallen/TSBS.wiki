Animated enemy is a common demanded thing in any sideview battle system. Some people just can't accept static enemies while the actors are animated. However, due to limited resources for animated enemies in RPG Maker, some people just deal with it. In TSBS, I offer static battler for enemy as the default setting due to the said reason. But you still can make it animated if you want with a few configuration. It's not that hard. Welp, here you go then...

## 1. Getting started
First, the obvious step would be prepare your animated enemy graphics. Put the graphics into `Graphics/Battlers` as usual. And The spriteset format should be same as the standard [Spriteset Rules](https://github.com/theoallen/TSBS/wiki/Getting-Started#2-spriteset-rules) that you've setup, include the sprite naming.

The second step is to put this notetag `<sideview: filename>` into enemy notebox. What is that means? Filename will refers to your enemy graphics base name (without additional number like _1, _2, etc...). Let me explain it by images.

This is how do you put the notetag

![Notetag](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy01.jpg)

By using that tag, it will use Vernon_1.png, Vernon_2.png, Vernon_3.png

![Battlers](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy02.jpg)

Why I made the notetag in this way? It's to separate the actual enemy graphics in game and in editor to make it easier. When setup enemy position in Troop database, it will not looks so messed up. Here is the comparison.

I usually found that when setup any sideview batte script, the editor usually looked like this.

![SBS editor](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy03.jpg)

It looks awful, I don't like it. By using TSBS, you can set any graphics just to be used in Editor

![SampleGraphic](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy04.jpg)

![Troop Editor](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy05.jpg)

Ok, actually it's done. You can see your enemy animated in battle screen. Cheers!

![Animated Enemy](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemygif01.gif)

## 2. Adjusting the Animated Enemy
After finish the simple step, now it's time to make some adjustment. 

### Flip Graphic
If your animated enemy graphics are facing left by default, you can flip the battle by put `<flip>` in enemy notebox. It will cause the graphic to be flipped.

![fliptag](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy06.jpg) → ![Flipped](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemy07.jpg)

### Default Moves
By default, enemy animations used same animation as the actors. Both used [Default Sequences](https://github.com/theoallen/TSBS/wiki/Getting-Started#3-default-sequences) in the [config - 2](https://github.com/theoallen/TSBS/blob/master/Config%202%20-%20Sequence%20(English).rb). That is why when you simply put the notetag `<sideview: filename>` it will works without any extra setup. However, you may have the idea how can you make the animation for enemy different from the actors, right?

As I already mentioned in [Instructions](https://github.com/theoallen/TSBS/blob/master/Instructions%20(English).rb) part, you need to expand notetag to be like this.

```
<sideview: battlername>
idle : key
critical : key
hurt : key
evade : key
return : key
counter : key
collapse : key
</sideview>
```

It's not necessary to change all the actions. If you want to change the idle sequence, then you can only put the notetag to be like this. And assume that the new idle sequence for the enemy battler is "VernonIdle"

```
<sideview: Vernon>
idle : VernonIdle
</sideview>
```

Then, create a new action sequence with "VernonIdle" as the key. Assumed that you sequence would be like this.
```
  "VernonIdle" => [
  [true,false],
  [:icon, "Clear"],
  [:pose, 1, 0, 30],
  [:pose, 1, 1, 4],
  [:pose, 1, 2, 4],
  [:pose, 1, 1, 4],
  ],
```
And the idle animation for the enemy will looks different from the actors

![AnimatedEnemy](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/animenemygif02.gif)

That's all I guess. Cheers!