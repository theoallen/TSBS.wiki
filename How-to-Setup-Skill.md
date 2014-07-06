There're many options you could use for skill. Such as setup the sequence, targeting, and add some special flags for skill. This page will tell you what are those options, how it works, and when you have to use it. Well, let's skip to tutorial then.

##1. Action Sequence
This feature is obvious since my battle system is for animated sideview battle. You could setup an action sequence for skill. However, before you set it up, you need to understand how it works. I divide the skill sequences in three parts. They're pre-action, main-action, and post-action.

![Action](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/action2.gif)
###1.1 Pre Action (Preparation)
Pre-action or preparation is an animation sequence that will be executed on before the main action. It has no target. So you can't use `[:target_damage]` or `[:move_to_target]`. The purpose of pre action is to give preparation animation sequence before it deals damage to multiple hits. You could set the pre-action by inputting this tag in skill notebox
```
\preparation: Sequence_Key
```
Replace the sequence key with text/string key from your action sequence. Example : 

![Notetag](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/skill01.png)

The pre-action sequence itself is optional. You can omit the tag if you feel it's uneccessary.
###1.2 Main Action
Main action is an animation sequence that will be executed after preparation and also the right place to put the `[:target_damage]` and any sequence command which related to target. Top put main animation sequence, simply put this tag
```
\sequence: Sequence_Key
```
Slightly different with the preparation sequence. If the preparation sequence is exeucted once, the main action will be repeated as many as the skill target. For example, you have a skill which has 4 random enemies. Then the main action also will be repeated 4 times.

Let me give you an example. This is the sample sequence : 
```Ruby
"Sample1" => [
[],
[:move_to_target, 45, 0, 20, 3], # <-- move trigger
[:pose, 2, 5, 10], # jump pose (half beginning)
[:pose, 2, 3, 10], # jump pose (half ending)
[:pose, 2, 1, 10], # Rest for a while
[:show_anim],      # Show animation
[:target_damage],  # Apply damage
[:pose, 3, 5, 2, "Swing"],  # Icon Swing
[:pose, 3, 4, 2],
[:pose, 3, 3, 8],
[:icon, "Clear"],  # Clear icon
],
```
Assume that the skill has the target scope as "All Enemies". The main action sequence will be repeated as many as the targets. Below is the sample animated gif. I put two enemies there.

![Repeated action](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/skill02.gif)

Let's compare if you put pre-action sequence before the main action. This is the sample sequence for pre-action
```Ruby
"Pre-Sample" => [
[],
[:pose, 3, 6, 15],  # Preparation pose
[:pose, 3, 7, 5],   # Preparation pose
[:pose, 3, 8, 35, "Pointing"],  # Pointing sword
[:cast, 2],       # Casting animation
[:wait, 45],      # Wait for 45 frames
[:icon, "Clear"], # Clear icon
],
```
Put them together in notetag

![Notetag](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/skill04.png)

The example gif would be like this

![preaction](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/skill03.gif)

###1.3 Post Action (Return)
Like its name. Post action will be executed after main action is done. You don't really need to define the post action for each skill. It's because it's already defined by default in [Config - 2](https://github.com/theoallen/TSBS/blob/master/Config%202%20-%20Sequence%20(English).rb), the second part, default sequence. This line.
```Ruby
Default_Return    = "RESET"     # Return sequence key
```
Every skill ending sequence will use that key sequence for general. That is why when you make a new skill, it will automatically going back to its original position. Let's study the default return sequence I made.
```Ruby
"RESET" => [
[false,false,false],
[:visible, true],
[:unfocus, 30],
[:icon, "Clear"],
[:goto_oripost, 17,10],
[:pose,1,11,17],
],
```
For general post action sequence, I put the `[:visible]` flag to `true` in case if you set `[:visible]` to `false` in main action, it will be switched back to `true`. I also clear the `[:focus]` and the battler icon as well. So, everything will be back to normal. I also put `[:goto_oripost]` to make it jump back to original position.

Note that even if you don't put any `[:goto_oripost]` there, it will still automatically move back to original position. It's not a bug, it's feature. So, the battler won't scattered anywhere.

To make an exclusive post action for skill, simply put this tag
```
\return: Sequence_Key
```
##2. Special Flag

> This page is underconstruction ....