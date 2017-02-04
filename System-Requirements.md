**MVP (Minimum Viable Product)**

* **User Interface**
	* Main Menu
		* Display Game Title
		* Start Game Button
		* Settings Button
	* Game Screen
		* Display Map
		* HUD Items
			* HP Bar
			* Time Hourglass
			* Stats?
	* Settings Window
		* Volume Slider
	* Controls
		* WASD + Enter or click for menu selection
		* "Twinstick"
			* WASD movement
			* Arrow Key attacks
		* Hotkeys
			* Map
			* Inventory
	* In-Game Menus
		* Inventory Window
		* Overworld Map

* **Game Logic**
	* Environment
		* Randomly generated map layout
			* Predefined "Rooms"
				* NESW Exits
				* "Arenas"
					* Enemies
					* Rewards (Orbs)
					* Enemies and Reward strength determined by "Level" attribute
				* Enemies and Reward strength determined by "Level" attribute
			* Surrouding rooms within a certain distance from the player are randomly selected, populated, and loaded in the background
			* Each "Level" extends infinitely in all directions
			* Exit to next level within a certain range (min, max distance) from the origin
			* "Skip" exits to higher floors may appear also (Speedrunning)
			* Chances to find good items decrease as the player moves away from the origin (especially sand)
		* "Wall" objects (No damage but player can't move through)
		* "Spike" objects (Environment objects that harm the player)
		* Doors
			* Locked and Unlocked
	* Player
		* Stats
			* Level
			* Experience
			* Health
			* Movement Speed
			* Attack Speed
			* Damage
			* Armor
			* Luck
		* Hourglass
			* Timer
				* Decreases on action - movement, attack, etc.
		* Inventory
			* Items
				* Consumable
					* Experience
					* Recovery ("Hearts")
					* Sand (Hourglass)
					* Stat Boosts (Orbs)
					* Keys
				* Static
					* Equipment
			* Inventory Menu
				* Equip Items
				* Use Consumables
		* Movement
			* Smooth (not gridlike)
		* Collisions
			* Environment (Harming and Non-Harming)
			* Enemies
		* Attacks
			* Ranged
			* Melee
	* Enemies
		* Stats
		* Types of Enemies
			* Scarabs
				* AI
					* Random
			* Mummies
				* AI
					* Following (A*?)
					* Fleeing (with reward)
					* Mirroring Player
			* Dart Traps
				* AI
					* Static (unidirectional)
					* Targeted
		* Random Item Drops (Consumables)

* **Creative**
	* Art/Sprites
		* Player
			* Movement
			* Attack
		* Environment
		* Enemies
			* Movement
			* Attack
		* Items
			* No change to player appearance initially, only in-inventory display
		* Effects
			* Damage (Player and Enemies)
	* Audio
		* Music
		* Sound Effects
