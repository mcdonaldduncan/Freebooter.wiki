This page is a document of my design process while creating my level for Void Dogs.

# Theme
The general theme we decided for our game was space outlaws. Even though it sounds vague, it was enough for me to come up with a compelling level that conveyed the space outlaws theme.

![image](https://user-images.githubusercontent.com/82006286/204948858-a2b843fe-f61a-4415-806d-7f0e043f5175.png)
## Story

The level takes place in the intergalactic port city, Venice 1054, a reference to the city in Italy and the quintuple star system, V1054 Ophiuchi. Within the past few days, the bustling and diverse city has become a desolate ghost town due to a massive prison break that took place on a refueling prison ship. Among the escaped is a valuable bounty that the player comes to collect.

I like this theme because it establishes the setting, gives a believable reason for who and why you are fighting the enemies in this level, and has a good reason for why the player is there. 

## Visuals 
One of my favorite parts of Venice, Italy is the maze-like canals and alleyways. I wanted to represent this in my level, but also have open arenas for the players to run around in and fight enemies.
![image](https://user-images.githubusercontent.com/82006286/204951248-415d3929-8363-4758-adbf-1f66fc205881.png)
![image](https://user-images.githubusercontent.com/82006286/204951288-702bc2b6-3efe-4d8b-86e9-f24cee8331da.png)
![image](https://user-images.githubusercontent.com/82006286/204951331-3838a8ad-875b-4024-a5e7-9957116304f1.png)

# Gameplay
I started designing my map with a list of features and enemies that I know would be present. This would serve as the framework that I would reference when creating the encounters and progression for my level.

## Environmental Gameplay Features
1. **Canals**. These would be an **environmental hazard** that the player would need to avoid. If the player falls in them, they would receive a **health penalty and be teleported nearby**.
![image](https://user-images.githubusercontent.com/82006286/204953946-4deb50e9-e579-413d-b192-816cd5c0ed3d.png)

2. **Locked Gates**. These would be used to **slow the player** from blasting through the level. They need to find a **key** that corresponds to the **door**. These can also be used to hide secrets. 

![image](https://user-images.githubusercontent.com/82006286/204954599-ed060f57-3732-4d02-9680-ed87aea337de.png)

3. **Boats**. This is a fun feature that also partially **slows the player** down as they ride it down a canal. These serve as **semi rail-shooter segments.** The player will be stuck on a small moving platform and need to **fight enemies as the boat moves**. 
![image](https://user-images.githubusercontent.com/82006286/204954381-164c839b-2ef8-45b4-ad43-247e1e3c79b7.png)

## Enemies
For more details on what the enemies do, go to the enemy metrics page.

1. Prisoner (A). A Swarmer type enemy commonly seen in groups.
2. Police Bot (B). Flying Drone enemy. Mobile, but low health.
3. Police Officer (C). Soldier enemy type. Can shoot the player from a distance.
4. Drug Dealer (D). Buffs enemy Swarmers. 

# Bubble Map and Top Down
With my theme established and the maps enemies and features defined, I can begin the process of creating a event map or Bubble Map as well as my first Top Down. This will likely change drastically over development so it may differ from the final version. 

## Bubble Map
![image](https://user-images.githubusercontent.com/82006286/204956146-806b1d81-1697-4fac-a71c-1aa00bb6e2eb.png)

I used the bubble map to get a sense of the level progression as well as what purpose each event would serve in the level. The Top Down is where I got a sense of the space the player would walk through.

## Top Down
![image](https://user-images.githubusercontent.com/82006286/204956590-5b5795f5-0296-4b52-975e-3001365175b4.png)
The Top Down gives a sense of space to the level, as well as maps out the events and enemies of the level. 

# First Iteration (11/4/22)
I made a 3D level based on my first top down. Some features and enemies weren't ready to use at the time of making this level.

https://youtu.be/s48mTzoBqqo

## Internal Feedback
Instead of playtesting, the team played it together and I received feedback this way. Some key takeaways are listed below.
1. Map isn't very representative of Venice / livable space.
2. Map lacked arenas to fight enemies in. Too narrow.
3. Level is too short.
4. Map could use more enemy types.
5. Level lacked verticality / felt flat.
6. More interesting shapes and props.

# Second Iteration (11/20/22)
Based on the internal feedback I got from the team, I updated the map.

https://youtu.be/-FkHU3Y_6vE

## Playtesting Feedback
This time we were able to get a lot of playtesting done and below is a list of playtesters and what they had to say.

### Ricky
1. Was unsure if the turret would shoot. Delay too long?
2. Suggested we added checkpoints.
3. Was able to cheese enemies in bookstore by not dropping down to 1F.
4. Level was too hard.
5. Enemies can go through doors.

### Casey
1. Turret felt OP.
2. Ran past everything.
3. Level felt too hard.
4. Suggested we added health regeneration / checkpoints.

### Chris
1. Ran pas everything.
2. Level was too hard.
3. Water didn't harm him and he walked on it to skip the boat segment. 

### Angelica 
1. Was confused by bookstore jumping puzzle.
2. Was startled by the sudden appearance of enemies on 2F of bookstore. Ended up figuring out a way to exploit their AI.
3. Utilized cover in soldier encounter on 2F of bookstore.
4. Level was too hard for them to beat, but mentioned how they felt motivated to keep trying.
5. Water hazard wasn't hazardous. 

### David
1. Suggested the first key is visible to the player.
2. Noticed various geometry in the bookstore that could be misleading for players. 
3. Suggested health pickups to populate level and help players last longer.
4. Was confused by turret puzzle fight.
5. Level wasn't very representative of Venice in certain locations. 


# Feedback Iterations
1.**Before**
![image](https://user-images.githubusercontent.com/82006286/205208453-fa1e919f-6734-453d-9c01-caae694b6435.png)

**After**
![image](https://user-images.githubusercontent.com/82006286/205208561-e158eefc-df07-42cd-ae61-0dcc8a9ecd8b.png)
This change was in response to a suggestion made by a playtester that the first key the player encounters is clearly visible to them. I agreed with this and made the change. 



2. **Before**
![image](https://user-images.githubusercontent.com/82006286/205208846-1a33c02c-d53b-4086-9c8e-e8a5dbcf170d.png)


**After**
![image](https://user-images.githubusercontent.com/82006286/205208915-122b1a84-c7cc-4a56-aace-18c73caf16fc.png)
A few playtesters noticed these gaps in the fallen bookshelves. What were supposed to be decorative barriers ended up being a confusing piece of geometry. They would try to walk through them, even if it led nowhere. I made changes to several of these barriers to avoid that confusion. 



3. **Before**
![image](https://user-images.githubusercontent.com/82006286/205209327-75c2091e-f3fa-411e-9cfe-ab83b200f12d.png)


**After**
![image](https://user-images.githubusercontent.com/82006286/205209357-b35253dc-ec4c-48c6-8c53-621478637ebb.png)
This was a major difficulty spike for many players. The issue I identified this being was that the intended way to go about this encounter wasn't clear enough to players. I wanted players to take a moment to avoid gunfire instead of running and gunning. I altered the arena to better nudge the player in this intended way of playing. I might return to this later to further refine it. 