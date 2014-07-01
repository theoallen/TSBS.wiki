This page will tell you how to get started to use TSBS for your RPG Maker VX Ace project. As some people said, my battle system is somewhat confusing to get started in. So, I decided to make this wiki to make it easier. Well, here you go...!

## 1. Installation
I assumed that you create blank project. Then put my TSBS script in these order. Just like what I've written in Readme file. Below material but above main. If you plan to use YEA Battle Engine. Put these below it.
- [Basic Modules v1.5b](https://github.com/theoallen/TSBS/blob/master/Basic%20Modules%20v1.5b.rb)
- [Instructions (English)](https://github.com/theoallen/TSBS/blob/master/Instructions%20(English).rb) OR [Instruction (Indonesian)](https://github.com/theoallen/TSBS/blob/master/Instructions%20(Indonesian).rb)
- [Config 1 - General (English)](https://github.com/theoallen/TSBS/blob/master/Config%201%20-%20General%20(English).rb) OR [Config 1 - General (Indonesian)](https://github.com/theoallen/TSBS/blob/master/Config%201%20-%20General%20(Indonesian).rb)
- [Config 2 - Sequence (English)](https://github.com/theoallen/TSBS/blob/master/Config%202%20-%20Sequence%20(English).rb) OR [Config 2 - Sequence (Indonesian)](https://github.com/theoallen/TSBS/blob/master/Config%202%20-%20Sequence%20(Indonesian).rb)
- [Implementation v1.3](https://github.com/theoallen/TSBS/blob/master/Implementation%20v1.3%20(Core).rb)
- (Optional) Put the [Overview and changelog](https://github.com/theoallen/TSBS/blob/master/Overview%20and%20change%20logs.rb) as well if you want. It just tell the overview of TSBS

The order would be like this 

![TSBS order](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start01.jpg)

If you plan to use any HUD scripts, I recommend you to put my scripts below the HUD.

Then the first step has done.

## 2. Spriteset Rules
**2.1 Sprite Dimension**

After finish installed my script in script editor. It's not done yet. You need to prepare the spritesets for your actors. First, you need to decide what kind of dimension of spriteset would be. For this tutorial, I took kaduki characterset as the sample. Go to [Config - 1](https://github.com/theoallen/TSBS/blob/master/Config%201%20-%20General%20(English).rb). Look at the MaxRow and MaxCol

![Sprite Dimension](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start03.jpg)

What is that mean? It's a sprite dimension / ratio. By inputting MaxRow to 4 and MaxCol 3, then the sprite ratio / dimension must be 3 x 4. Kaduki battler sprite and default sprite for RPG Maker use this. Let me explain to you by image (P.S : It's Soleil from sample game).

![Sprite Dimension / Ratio](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start04.jpg)

Once you decide the the sprite dimension, then the rest of battler image size should follow the rules. My battle system script doesn't allow dynamic spriteset size like Victor did. But instead, I give you a compensation. That's free pose sequence. You will know later.

The spriteset graphics need to be placed inside Graphics/Battler.

![Battler](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start02.jpg)

**2.2 Sprite Naming**

Like what I have said in [Instructions](https://github.com/theoallen/TSBS/blob/master/Instructions%20(English).rb). The sprite file name must begin with battler's name (actor / enemy) and ended with number. The format is `actorname_number.png`. For example `Eric_1.png`. The purpose of the number is for pose sequence (explained in other page. P.S: Not created yet). You will understand if you ever use Tankentai VX version.

Let me explain to you by images. This is Eric from database. The actor name is 'Eric' as you have noticed

![Actor database](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start05.jpg)

And here are spriteset for Eric. (Don't get bothered by the battler graphics. It just sample)

![Eric Battler](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start06.jpg)

Same goes to other actors. The battler name should follow the actor name ended with number. 

## 3. Default Sequences
After imported the battler graphics, the last part is to define the default action sequence. They are idle, hurt, evade, and such. Look at [Config - 2](https://github.com/theoallen/TSBS/blob/master/Config%202%20-%20Sequence%20(English).rb) at the second part. There are default sequences. 

![default sequence](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start07.jpg)

What is that mean? `Default_Idle` store the key sequence for idle animation. So, the default idle animation for all actors by default is the one you just set it up. `Default_Critical` store the key sequence if actor is on critical condition (default value is 25% in [Config - 1](https://github.com/theoallen/TSBS/blob/master/Config%201%20-%20General%20(English).rb)). And for the rest is self explanatory I think. You have to fill all the default sequences except `Default_Intro`. It's optional.

....

> Please be patient that this page is Under construction ...