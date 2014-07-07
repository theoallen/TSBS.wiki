One of the TSBS features which I'm so proud is that you could make branched condition for action sequences. If you come across a certain condition, you could make a change the battler sequence animation. Let say that if the active battler under influence of a certain state, the action sequence will be different. It will perform damage 3 times instead of one. Or, different weapon will use different action sequence if you going to use a skill. This will come in handy if you want to expand all possibilities and battle system features. 

There're two commands avalaible to use. They are : 

1. `[:if, "Script", true, false],`
2. `[:case, "Script", {}],`

##1. If else branches
Similar as RPG Maker eventing. "If else" branches allow you to make two branch. If the condition is true, and if it's false. In TSBS, you could do the same. By using script call, it checks whether it will return true or not. The command format is
```Ruby
[:if, "Script", true, false],
```
You need to replace the "true" with other things. "False" could be omited if not necessary to have alternative move if the condition is false. There're three avalaible options to replace the "true" and "false". 

**1. Replace it with Action Key**

As you already know, all registered action key have their own String Key. You could call those registered action sequences by putting its key. An example : 
```Ruby
[:if, "!state?(16)", "Sol_BlackState", "Sol_BlackRecharge"],
```
That's mean if the subject / action battler has no state 16 influenced, it will call the `"Sol_BlackState"` sequence. Otherwise, it will call the `"Sol_BlackRecharge"` (Soleil Blackhole Force from sample game, ED; Skyward Temple)

**2. Replace it with Single Line Action**

Another alternative. For some case, it's unecessary to register a new action sequence just for a single line action. What is that mean? Perhaps you only need to put a single `[:add_state, 30]` or such. And that't totally makes no sense if you need to register it as
```Ruby
"AddState" => [
[:add_state, 30],
],
```
So I made an alternative, you could put a single line action for it. An example from Flay's normal attack (Sample Game).
```Ruby
[:if, "target.result.hit?", [:add_state, 30, 100]],
```
It means that if target is successfully being hit, state 30 will be applied to target.

**3. Replace it with Multiple Line Action**

Similar as single line action. But this alternative, you could put many action sequences together. The format is same as how do you set up a new sequence. Without putting any sequence key. Here is the format
```Ruby
[:if, "Condition script call",
  [
  [:command, 1, 1],
  [:command, 1, 1],
  [:command, 1, 1],
  ],
  # Add more
],
```
Sample usage
```Ruby
[:if,"target.result.hit?",
  [ 
  [:target_slide, -5, 0, 3, 0], 
  [:slide,-5, 0, 3, 0],
  ],
], 
```
##2. Case branches
> This page is under construction