Phase 1.0 (all ideas are very expandable, but this is just to specify the base game to make sure we can have something playable and fun by the end of the semester)


Name:
- Tomb of Hauhet (T.O.H)


Theme:
- Egyptian


Objective:
- defeat Hauhet on "level" 9
	- This is done by getting 3 keys on different levels after having won the arena on that specific level
	- This must also be done before sand in your hourglass runs out (fun fact: this is why we chose the Egyptian God of Time, Hauhet). 
	

Level Design:
- Each level has:
	- arenas with a known reward (keys, stat boosts, items, etc)
	- 4 exits that lead to the different levels. All entrances are connected, s.t. you cannot get blocked from each level. Eventually we could implement Zach's idea of levels having all exits, but just because the can get to level doesn't mean they can get to all exits in the level, but maybe this is a bit much for phase 1 at the moment


Controls:
- "Twinstick" of WASD for movement and arrow keys for shooting… Movement is also smooth, NOT gridlike.
- upgrades will come in the form of orbs, which increase stats.
- stats are:
	- walking speed
	- attack speed
	- attack damage
	- health
- leveling up (getting 20xp as described in Jakes document) will randomly increase one of your stats by 1.
- Weapons:
	- for phase 1, just a projectile… We can get deeper in this later.
- Health… We will start with like 20 health, leveling up gives you 10 health, misc. health pickups exits…


Enemies (for phase 1):
	- Scarab beetles… No a.i. other than the fact that the move around and hurt the player when they're touched… They can bounce around (think envy from Binding of Isaac)
	- Mummies that follow you when they see you. Maybe libgdx has some A* search algorithm that they already have, OR we could constrain some circle around them and once the player breaks that circle, they will follow the player. 
	- Passive dart trap. It's something that's constantly going off that you have to time out to get through. Simple!
	- Eventually bosses, but for phase 1 we could just spawn a buttload of enemies in the arena… but eventually having bosses in some of the special key arenas would be sick


Enemy Scaling:
	- Scarab beetles go faster
	- Mummies go faster
	- level 3-5 are poison darts, levels 6-9 are…. very strong darts that hurt hecka bad
	- Bosses we'll just design for each level once we get there. Right now the final "boss" is just a ton of enemies in a bigger room.


Items/pickups:
	- Orbs as rewards from the arenas.
	- enemies have small chance of dropping health
	- keys for the eventual final boss
	- obviously more to come, but this is just phase 1