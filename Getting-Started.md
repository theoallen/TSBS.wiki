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
**2.1 Sprite dimension**

After finish installed my script in script editor. It's not done yet. You need to prepare the spritesets for your actors. First, you need to decide what kind of dimension of spriteset would be. For this tutorial, I took kaduki characterset as the sample. Go to [Config - 1](https://github.com/theoallen/TSBS/blob/master/Config%201%20-%20General%20(English).rb). Look at the MaxRow and MaxCol

![Sprite Dimension](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start03.jpg)

What is that mean? It's a sprite dimension / ratio. By inputting MaxRow to 4 and MaxCol 3, then the sprite ratio / dimension must be 3 x 4. Kaduki battler sprite and default sprite for RPG Maker use this. Let me explain to you by image.

![Sprite Dimension / Ratio](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start04.jpg)

The spriteset graphics need to be placed inside Graphics/Battler.

![Battler](https://dl.dropboxusercontent.com/u/41797508/tsbswiki/start02.jpg)

> Please be patient that this page is Under construction ...