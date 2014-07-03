Ok guys, by this page I will tell you how exactly the action sequences in TSBS are executed. It's important because if you understand the basic execution manner of TSBS, you surely could make a good or even awesome action sequences. Here you go!

##1. TSBS Adapt RPG Maker Eventing
Let me explain the basic idea. If you're eventing master, or at least know how to do event, you should understand quicker. As you know, all event commands will be executed until there's any wait commands. Event command wait are included in : 

1. Wait command
2. Show Message
3. Move route (if you check the wait for completion box)
5. Show animation (if you check the wait for completion box)
6. Show balloon icon (if you check the wait for completion box)
7. Tint screen / Shake screen / Flash screen /Show weather (if you check the wait for completion box)
8. Move picture (if you check the wait for completion box)

If you put any of those commands, the event command will be halted until it's done, right? If you want to add items, you just need to put change item command together and it will be executed at same time. And If you want to make a simultaneous movement, you just need to make a two different move routes. And don't check the wait for completion box. Then, two or more characters will have their movement routes. Yet, it still updates the surrounding sprites like autonomous movement. 

Same goes to my TSBS. I adapt how default eventing handles those multitasking. Meanwhile the skill action sequence is being executed, it still update another movement. Such as idle stance for another battler. My TSBS is likely executed all sequence commands until you explicitly set the wait command. In my TSBS, those wait commands are included in : 

1. `[:pose,],`
2. `[:wait],`

Wihtout those two commands, all command will be executed at same time. It's up to you actually how do you gonna set them up.

##2. Triggers and Timing
Almost of all TSBS sequence commands are just "triggers". What is that means? Triggers aren't really do anything until you give them a time duration for execution. For example, you want to move your actor to target by using `[:move_to_target, 50, 0, 15, 0]`. It means that you move the actor with additional X coordinate 50 from the target (i.e, if the target coordinate X is 150, your actor will be placed in 200) and the travel duration needs 15 frame to complete its task.

The action sequence would be like this : 
```Ruby
[:move_to_target, 50, 0, 15, 0],
[:wait, 30], # <-- give the time for movement. It could be 15 frames or more
```
And the example gif would be like this

![Move to target](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/sequence01.gif)

Or alternative way, you could set the wait by using `[:pose]`. Let say that the character would like to jump to target. Then you need to change the wait method. Take a look at the battler graphics

![Battler](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/sequence02.png)

For jumping pose, you need to take 5 for half beginning of movement and take 3 for the ending. And then, actor need a "rest" for a while after taking movement. Then the sequence would be like this

```Ruby
[:move_to_target, 50, 0, 46, 3], # <-- move trigger
[:pose, 2, 5, 23], # jump pose (half beginning)
[:pose, 2, 3, 23], # jump pose (half ending)
[:pose, 2, 1, 45], # "Rest" after perform move
```
Example Gif

![Jumping](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/sequence03.gif)
> This page is underconstruction. Please wait ...