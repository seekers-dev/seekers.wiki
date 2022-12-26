# Game Concept
Players compete by controlling little circles called "seekers". Every player has an underlying program, its AI. The player with the most points after a certain time wins.

Players recieve points by bringing balls, so called "goals", to their camp.

![](https://user-images.githubusercontent.com/37810842/207417325-30e82c8b-b53b-44e7-9d41-ca431dc579e2.png)

In this image you see two AIs competing. Each AI gets assigned a color. 
* The colored squares are the camps of their respective AI.
* The colored big circles are the seekers of their respective AI.
* The little purple circles are the goals.

## Physicals
Every physical (seekers and goals) has a **velocity** as well as a **position**. They glide on the game surface with friction. The world is shaped like a torus, that means seekers come out the other side if they "hit a wall".

> TODO: How does friction work, exactly?

> TODO: Wich trajectory do the seekers follow?

## Seekers
Seekers are physicals.

Seekers have two attributes:
1. **target** (Vector (position))
2. **magnet strength** (float (number))

Seekers always accelerate with the same constant acceleration towards their target.

Their magnet can attract (positive magent strength) or repel (negative magnet strength) goals. This is useful when transporting goals to the camps.
The magnet is considered "on" if its strength is unequal to zero.

> TODO: max speed

### Magnet Slowdown
When the magnet of a seeker is turned on, its max speed gets multiplied by [`seeker.magnet-slowdown`](https://github.com/seekers-dev/seekers/wiki/Configuration#seeker), a value in the config.

### Disabled Seekers
If two seekers collide, they are at risk of getting disabled.
* If you have your magnet turned on, you will get disabled.
* If both have the magnet turned off, both will get disabled.

Disabled seekers don't accelerate and their magnet turns off. Seekers are disabled for a certain amount of time.

## Goals
Goals are physicals. 

A player recieves a point when a goal stays in their camp for a certain amount of time.
* The time spent in a camp is accumulated, that means it can temporarily exit the camp.
* If the goal enters another player's camp, its timer resets.

When a goal is scored, it gets placed at a random location and gets assigned a different id.

## Players
Every time the AI is called, it can change the
1. **target**
2. **magnet strength**

of each of it's seekers. 

To make this decision, it is aware of the whole game. This includes and is limited to:
* your own seekers
* the seekers of your opponents
* all goals
* all camps
* the passed playtime

### Seeker Information
* position, acceleration, velocity
* player (owner)
* magnet strength
* target
* time until they get enabled again

### Goal Information
* position, acceleration, velocity
* owner of the camp they were in last
* time that they spent in that camp

### Camp Information
* position and dimensions
* owner 