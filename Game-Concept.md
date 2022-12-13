# Game Concept

In this game, players compete by controlling little circles called "seekers". Every player has an underlying program, its AI. The player with the most points wins.

Players recieve points by bringing balls, so called "goals", into their camp.

![](https://user-images.githubusercontent.com/37810842/207417325-30e82c8b-b53b-44e7-9d41-ca431dc579e2.png)

In this image you see two AIs competing. Each AI gets assigned a color. The purple little circles are the goals, the colored squares are the camps of the respective AIs and the colored big circles are the seekers of the respective AI.

## Physicals
Every physical (seekers and goals) has a **velocity** as well as a **position**. They glide on the game surface with friction. The world is shaped like a torus, that means seekers come out the other side if they "hit a wall".

## Seekers
Seekers have two attributes:
1. **target** (Vector (position))
2. **magnet strength** (float (number))

Seekers always accelerate with the same constant acceleration towards their target.

Their magnet can attract (positive magent strength) or repel (negative magnet strength) goals. This is useful when transporting goals to the camps.
The magnet is considered "on" if the strenght is unequal zero.

### Disabled Seekers
If two seekers hit, they are at risk of getting disabled.
* If you have your magnet turned on, you will get disabled.
* If both have the magnet turned off, both will get disabled.

Disabled seekers don't accelerate and their magnet turns off. Seekers are disabled for a certain amount of time.

## Players
Every time the AI is called, it can
1. change the **target**
2. change the **magnet strength**
of it's seekers. 

To make this decision it is aware of the whole game. This includes:
* your own seekers
* the seekers of your opponents
* all goals
* all camps
* the passed playtime

The following information is contained in every seeker:
* position, acceleration, velocity
* player
* magnet strength
* target
* time until they get enabled again

## Goals
...