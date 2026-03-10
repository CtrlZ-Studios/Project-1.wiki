# Narrative Structure
## Background Storyline
Centuries ago, on the planet Aries, a boy named Alex Kidd lived on Mt. Eternal. For seven years, he trained in the ancient martial art of Shellcore, which gave him the ability to shatter rocks with his bare fists.

One day, as he leaves the mountain, he encounters a dying man who reveals that the peaceful city of Radaxian has been conquered by the evil tyrant Janken the Great. Janken has kidnapped King Thunder (the true ruler), Alex’s twin brother Prince Egle, and Princess Lora. Alex must journey across Miracle World, defeat Janken’s henchmen (the Janken Guards), rescue his family, and recover the magical Crown to restore peace to the land.

# Level Analysis
The game consists of 17 distinct stages. Below is a breakdown of the level progression, difficulty, and contents.
| Stage	| Name | Key Enemies | Boss | Features & Items
| --- | --- | --- | --- | --- |
1-2 | Mt. Eternal | Birds, Frogs | Gooseka the Slippery | Downward to horizontal scrolling. Introduces Baums (money). First Janken match.
3 | Lake Fathom	| Bats, Fish | None | Sukopako Motorcycle introduced. Fast auto-scrolling.
4-5 | Island of St. Nurari | Birds, Scorpions | None | Shops introduced. Peticopter aerial sections.
6 | Village of Namui |Bats, Frogs | Ox | Focuses on an animal mini-boss physical fight.
7 | Mt. Kave | Monkeys, Bats | Chokkinna the Sly | Second Janken match.
8 | The Blakwoods | Scorpions, Monkeys | Grizzly Bear | Heavy use of indestructible blocks. Animal mini-boss physical fight.
9-10 | Bingoo Lowland | Birds, Fish | Parplin the Pursuer | Suisui Boat introduced. Third Janken match.
11 | Radaxian Castle | Knights, Bats | Gooseka the Slippery | Maze-like level. Rescue brother Egle. Janken + physical fight.
12-13 | Radaxian City | Birds, Flames | Chokkinna the Sly | Fast-paced platforming. Janken + physical fight.
14-15 | Kingdom of Nibana | Various | Parplin the Pursuer | Intense platforming. Janken + physical fight.
16 | Janken's Castle | Knights, Flames | Janken the Great | Final Janken + physical fight.
17 | Lake Deep | Fish, Bats | None | Final underwater maze and puzzle room to unlock the Crown.

# Collision Layout
The game uses a Grid-Based Tile System (originally 16x16 pixel tiles).
* AABB Collision: Use Axis-Aligned Bounding Boxes. The player’s hit box is slightly smaller than the visual sprite to allow for narrow escapes.
* Tile Types:
  * Walkable: Ground, solid stone blocks.
  * Destructible: Star blocks (destroyed instantly by a punch hitbox).
  * Lethal: Spikes, lava, toxic water.
  * Passable: Background elements, standard water (alters gravity/friction but doesn't block movement).

# Boss Encounters & Mechanics
In Alex Kidd in Miracle World, bosses are divided into two distinct categories: Animal Mini-Bosses that require traditional combat, and the Janken (Rock-Paper-Scissors) commanders.
## The Janken Commanders
The primary bosses are Janken the Great and his three henchmen. Fighting them temporarily suspends standard platforming and triggers a Best-of-3 game of Rock-Paper-Scissors.
* The Henchmen: * Gooseka the Slippery (Stone Head): Fought in Stages 1-2 and 11.
  * Chokkinna the Sly (Scissors Head): Fought in Stages 7 and 12-13.
  * Parplin the Pursuer (Paper Head): Fought in Stages 9-10 and 14-15.
  * Janken the Great: The final boss, fought in Stage 16.
* Phase 1 (Janken): The player and boss select a hand shape. If the player wins 2 out of 3 rounds, the boss is defeated (early game). If the player loses, they lose a life.
* Phase 2 (Physical Combat): During the second encounters with the henchmen (Stages 11, 12-13, 14-15) and the fight with Janken (Stage 16), winning the Janken match does not immediately end the fight. The boss's head detaches and attacks Alex. The player must dodge the floating head and punch the boss's vulnerable body three times to win.
* The Telepathy Ball: If the player collected this item, a thought bubble appears over the boss's head revealing their intended Janken choice.
## Animal Mini-Bosses
These bosses act as physical skill-checks and do not involve the Janken minigame.
* The Ox (Stage 6 - Village of Namui): Charges directly at Alex. The player must time their jumps to avoid the charge and punch the Ox in the head.
* The Grizzly Bear (Stage 8 - The Blakwoods): The bear swings a sword and works in tandem with a monkey sitting in a tree throwing projectiles. The player must navigate the projectiles while getting close enough to punch the bear.

# Gameplay Mechanics & Architecture
## Core Rules
* One-Hit Death: Taking damage from an enemy or hazard results in instant death and the loss of a life.
* Economy: Destroying Star Blocks or defeating enemies drops Baums (gold). This currency is spent at shops.
* Momentum: Alex has acceleration and deceleration. He slides slightly when stopping.

## Object Categorization
### 1. Player Character (Alex Kidd)
  * Properties: Position (X, Y), Velocity (X, Y), State (Idle, Run, Jump, Fall, Swim, Punch, Dead), Wallet (Baum amount), Lives.
  * Hitboxes: Body Hitbox (vulnerability), Fist Hitbox (active only during the punch animation frame).
### 2. Non-Player Characters (NPCs)  
* Basic Enemies: Birds (sine-wave flight), Frogs (hopping arcs), Scorpions (horizontal patrol), Monkeys (throw projectiles).
* Chaser: The Ghost (spawns from cursed boxes, stalks the player, invincible).
* Bosses: Janken commanders and animals (require specific state machines).
* Friendly NPCs: Shopkeepers, Prince Egle, King Thunder.
### 3. Room Objects
* Solid/Static: Floor tiles, walls.
* Interactable: Star Blocks, Question Mark Blocks, Ladders.
* Hazards: Spikes, Flame jets.
### 4. Scoring & Health Objects
* Collectibles: Baums (small and large bags), Alex Doll (1-Up).
* Power-ups: * Power Bracelet: Changes punch to a ranged energy wave.
  * Telepathy Ball: Allows the player to see the boss's Janken choice before confirming.
  * Cane of Flight: Grants temporary flying.
  * Magic Capsule A & B: Spawns attack helpers or a protective shield.
### 5. Controller Objects (Managers)
* GameManager: Tracks score, lives, current level, and overall game state.
* InputManager: Translates raw hardware inputs into game actions.
* CollisionManager: Checks overlap between hitboxes every frame.
* JankenController: Handles the UI, timer, and win/loss logic for the Rock-Paper-Scissors minigames.

## Events & Actions
| Event Fired | Action Executed |
| --- | --- |
| OnPlayerHitboxOverlapEnemyHitbox | Call KillPlayer(), decrement life, reload checkpoint/level. |
| OnPlayerFistOverlapStarBlock | Call DestroyBlock(), trigger particle effect, spawn Baum/Item. |
| OnPlayerOverlapWaterTile | Change Player State to Swim, reduce gravity variable, alter movement logic. |
| OnPlayerOpenBox(Ghost) | Spawn Ghost NPC, trigger chase behavior routine. |
| OnBossRoomEnter | Pause level scrolling, spawn Boss, trigger JankenController. |

## Controls
### Game Actions to Input Mapping:
| Game Action | Keyboard Mapping | Gamepad Mapping (Xbox/PlayStation) |
| --- | --- | --- |
| Move Left/Right | Left/Right Arrows or A/D | D-Pad Left/Right or Left Analog Stick |
| Crouch | Down Arrow or S | D-Pad Down |
| Look Up / Enter Shop | Up Arrow or W | D-Pad Up |
| Jump / Swim Up | Spacebar or Z | A Button / Cross Button |
| Punch / Attack | X or Left Shift | X Button / Square Button |
| Pause / Inventory | Enter or Escape | Start / Options Button |
| Select Item | Arrow Keys | D-Pad |
> Note on Jumping: The jump height in Alex Kidd is variable. If the user holds the Jump button, the Velocity.Y should sustain upward momentum longer than if they quickly tap it.