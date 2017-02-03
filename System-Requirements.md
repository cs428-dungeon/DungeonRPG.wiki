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
		* Randomly generate map layout (Simple Version)
			* N X N grid of connected tiles (constant or increases on deeper levels?)
			* Predefined "Tiles"
				* NESE Exits
				* "Arenas"
					* Enemies
					* Rewards
					* Enemies and Reward strength determined by "Level" attribute
				* Enemies and Reward strength determined by "Level" attribute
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
