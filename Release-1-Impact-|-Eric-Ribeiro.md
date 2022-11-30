# Release 1 Impact

## Turret Enemy
Altough I made more enemies, the turret enemy was the only one I made which got added to the first release.

During the wall running section of the map, you could see multiple turrets which shoot the player as they are running along the walls.

The turret enemies work with two states.
1. Look for target.
2. Shoot target.

On 'Look for target'. The turret will point towards the player and shoot raycasts. If these raycasts hit the player, this means it has line of sight with the player. This will cause it to swap to 'Shoot target'.

On 'Shoot target'. The turret shoots raycast that deal damage to the player, however, if it looses line of sight with the player, it will swap back to 'Look for target' state.

This is what that segment looked like. 

![image](https://user-images.githubusercontent.com/71297100/198499982-87dda019-e21a-441e-a04c-da3cd7f12658.png)

***
## Flying enemy
A flying enemy can guard or wander. 
1. On guard, it will stay in a spot and guard that spot. 
2. On wander, it will wander around spots you choose.

Other states are 
1. Chase, this happens when it finds line of sight with the player. It will chase and shoot the player.
2. Original Spot, this will send the enemy towards its original spot if the player walks too far away from it.
3. Relocating, this happens every few seconds and it will cause the monster to move to the sides to cause it to feel more alive or sentient

![image](https://user-images.githubusercontent.com/71297100/198698434-6a5f5615-22e9-4eec-9d98-4e8591e25d6f.png)

***

## Bullet Collision VFX implementation
I want to make it clear that I did NOT make the VFX itself, but I did implement it into the game. 

If the bullet hits something that has the IDamageble interface, it will cause play a VFX, in this case, a blood splatter.

![image](https://user-images.githubusercontent.com/71297100/198500530-552c7f67-b902-462d-affa-01a6d2efea17.png)

***

If the bullet hits something that does NOT have the IDamageble interface, it will play a sparks particle.

![image](https://user-images.githubusercontent.com/71297100/198500656-6adcb250-aae2-41b1-a179-ad516093bfd9.png)

***

***
