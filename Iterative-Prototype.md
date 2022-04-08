# Oblivion
**It's an experimental therapy**

## Design Hypothesis
Oblivion is a continuation of [**Dodge**](https://github.com/tonylindorock/cart315-2022/wiki/Prototype-2), a prototype for me to explore using Unity physics as a major part of the gameplay. 

_Previously, players will need to dodge different kinds of food rolling down from a ramp. Upon being hit, the player will be launched into the air. The platform is narrow, so there is a chance that players will fall into the abyss below..._

However, I have rebuilt the game from the ground up while keeping the same assets. I also utilized scripts from other prototyes and continued to improve my FPS controller. In this prototype, players will go through several levels by following instructions from a screen and solving puzzles. Dodge is evolved into "dodge ball" since all the food can be picked up and thrown by players.

There are still some features unimplemented, such as trachcan robot enemies, throwing force control, and moving platforms.

### Features
- Simple, minimal environment
- Stylized models and particle effect
- Responsive physics
- Better FPS controller
- Picking up and throwing!
- Baked lighting
- Raycast
- Advanced signal system
- Dodge ball like combat (not yet implemented)

## Questions
1. What do you think this game is about?
2. What did you feel about the control and the gameplay?
3. Right now, all the levels are tutorials. Did they do a good job introducing you to the game?
4. If you were the level designer, do you have any amazing idea for a future level? Or do you have something in mind to improve a current one?
5. What is your thought on a timer? Do you think players should have limited time or unlimited in a level?
6. In Level 3, the tv screen is changed to a hologram. Do you prefer the hologram or the tv displays in other levels?
7. Do you think throwing produce into enemies would be a great addition to the game? Or do you think focusing on puzzles would be a better choice?
8. Did you have any other issue with the prototype? Or do you have any other comments?

## Playtest Notes
### Speculation
Most playtesters thought of the game Portal which the protagonist is trapped inside a testing facility. Some thought the game was about health or food or OCD.

### Control & Gameplay
Most people thought the control and the gameplay were smooth and solid. Some found the walking a little bit slippy. One felt the throwing was a bit too low. One playtester had some issue with jumping that sometimes the character did not jump high enough.

### Level Impressions
Everybody agreed that all levels did a great job of introducing controls and rules to the player.

### Thoughts for a level
Most people proposed something new for a future level. Two of them wanted to see the comeback of Dodge mechanic. One person suggested moving or rotating targets and platforms so that players have to aim. One playtester mentioned juggling and different functions for different food. Another tester proposed a more complex food matching level that players have to remember which produce is in which box. 

### Timer
All playtesters did not oppose the idea of a timer in a level, but it only depends on what type of gameplay I want to achieve in the end. The timer is a good idea to increase the difficult.

### Screen or Hologram
The majority thought the hologram was better. The rest liked the screen better. One person mentioned that TV reminded them of someone was watching from somewhere.

### Combat or Puzzle
All players thought focusing on puzzles was a better approach though some of them also felt adding enemies could be a good idea but had to be done right.

### Other issues
Most playtesters did not have any issue with the prototype. Some of them liked the aesthetic. One playtester suggested to speed up the update time for hints on the screen.

## Reflection
The game is partially inspired by Portal so it makes sense that most players thought of it. I wanted to capture the same loneliness that it has. However, I kept the warm colour palette from Dodge because I didn’t intend to re-create Portal but something more of my style. The other things that other playtesters suggested were also very intriguing, especially OCD. Perhaps, the story could be about a patient overcoming their strange medical problems.

I’m glad to see all the playtesters had a good experience with the control and gameplay. Though I reused my previous FPS controller, I added more logic to implement acceleration/momentum, ceiling detection, jump buffer, ability to run, and other improvements. Finally, I completed the objective I attempted in my first prototype, making a fully fledged FPS controller. For the gameplay, even though I had remade the game, half of the gameplay still ties to the physics in Unity. I improved the aiming so that object gets thrown towards the center of the screen. As for the jump issue, I encountered it once or while, but I haven’t had any issue now. Hopefully, it was caused by something before I reworked the code.

This is my first prototype with multiple levels, and I knew I needed to have a natural and well paced progression, starting from introducing individual game mechanic to combining them into more complex puzzles. Though all players expressed the levels were pretty good. I still made some changes so that players will have to think.

Everyone suggested something that can be added to the game. The combat/dodge ball system has been implemented, but I didn’t get to include it in a level. Hopefully, my last prototype can demonstrate this mechanic. Non-static platform is definitely something worth adding. Different produce with different functions can really make the game more unique.

Because all the throwable object has a destroy script that it will self destroy after some time, I thought about adding a timer in a level so that players only have limited time to finish the puzzle. Based on playtesters’ opinions, I guess timer could be present in some certain levels.

When I was making level 3, I had an issue with the TV screen because I couldn’t figure out a spot to place it that players would see it while not get affected by it. As a result, I changed it to a hologram so that players can see it and walk through it. Testers gave mixed reviews, so I think I could keep both in the game. One person’s thought about someone watching the player gave me the idea to add security cameras in all the levels.

From the beginning, I wanted to have both combat and puzzles in this prototype. Since I didn’t fully implemented the enemy before the playtest, I could only ask if people would want it. Luckily, I got a chance to show it to my live playtester, and I received some positive feedback.

Luckily, nobody had any major bug with the game. With everything I’ve built from the three prototypes, I’m fairly satisfied with this one. I thought it was a good choice to keep the original art style from Dodge because many people liked the aesthetic. However, there’re still some room for improvement and some more levels to make a more complete prototype for the last playtest. 

## The Road to the Final
There’re several changes between the iterative and the final prototype. All of them were intended to make the game more refined and complex. These changes can be found in UI, gameplay, level design, and sound effects. 

First, I’ve transformed the main menu into something that looks like what you can see from a security camera. The screen will shift slightly based on the mouse movement, reassembling a moving wall camera. In addition to that, I have added actually security cameras that will always follow the player around in all the levels so that it will confirm the idea that someone is watching. I also decided to play Make Your Own Kind of Music at the start, simply just to create an up-beat and eerie atmosphere. The music will also become muffled when players start the game, making it sound like it’s coming from another room.

In the 2nd level,  I added a deck in the middle so that players have to jump to get to the apple. I guess that’s one way to let player get familiar with jumping. I also wanted to hint that jumping and then throwing can help reach further, but since I’ve increased the throwing distance, it became unnecessary.

In the 4th level, I moved the carrot to the top of the security camera and hid the apple behind some boxes. Comparing to the original level design, this revised version has more puzzle elements in it. Players are not just walking to the produce, picking it up, and throwing it. They now will have to think for a few seconds to realize what should they do to get to that carrot and the apple.

Levels 5, 6, and 8 are all newly added levels that showcase the enemy and the combat system in the game. In the beginning of 5th level, players should see the first enemy robot getting hit by the apple. It can hint that enemy will die upon being hit by an object. Another robot behind the glass with text on the hologram should help demonstrate and explain the enemy’s behaviour to players. If players are feeling curious, an opening on the glass in the end allows them to test if they can kill the robot by hitting it with an apple.

The 6th level combines the hit-the-target objective from level 2, parkour in level 3, and enemy robots. Players will face the possibility of being pushed off the platform before getting to the pumpkin. If feeling unsatisfied or revengeful, players can kill the enemy with the pumpkin before heading to the next level.

Level 7 is unlike any level in the game. Instead of going forward, players are prompted to go down. It is inspired by the design level in Questionable Ethics, a custom-made map in Left 4 Dead 2. This level is purely here for the purpose of slowing down pace before the final level in the prototype. Players can play it safe or not. I enabled the fog to prevent players from just jumping down and landing on the exit since they can’t easily see what’s down there.

Lastly, for the 8th level, it is one level I’m not too positive about. At first, I wanted to have the most epic sequence which players would have to fight through a lot of enemies before reaching the end, but the original design I tested was not very engaging and necessary. I could’ve rewritten the level objective script so that I could have an objective that requires players to kill all the enemies. However, I was running out of time so I improvised. Instead of killing all the robots, players can just run to the exit and beat the level. Though there’re a lot of enemies, players have the option not to fight them. The line of produce prompts players to pick them up and fight the enemy, but they totally don’t have to. Although it was not what I originally had in mind, I do think this design has some level of ingeniousness by providing players invisible choices. 

***
<h3 align="center"> Credits </h3>

    MODELS
    https://assetstore.unity.com/packages/3d/props/food/3d-props-adorable-foods-31249

    HDRI
    https://polyhaven.com/a/studio_small_08

    TEXTURE
    https://www.kenney.nl/assets/prototype-textures

    SFX
    Make Your Own Kind of Music by Union Of Sound, https://www.youtube.com/watch?v=FXiMGMLdBOQ