# UI Section

## 1. Menu Workflow

The UI flow in Alex Kidd in Miracle World is minimal by design, which was common for Sega Master System titles from 1986.

### Flow Diagram

```
Title Screen → Gameplay → Pause/Shop Screen → Gameplay
                       ↓
                  Game Over Screen
                       ↓
                  Title Screen
```

### Title Screen
The title screen displays the **Alex Kidd in Miracle World** logo alongside a brief animation. The player is prompted with **"PUSH START BUTTON"** to begin. No main menu or option screen is present. The game begins immediately upon pressing Start.

### Gameplay Screen
During active gameplay, the screen is entirely dedicated to the game world with no persistent HUD overlay. All status information is accessed via the pause screen.

### Pause / Shop Screen
Pressing the pause button freezes gameplay and brings up the status and inventory screen at the bottom of the display. This screen has two purposes: it acts as both the **HUD** and the **in-game shop interface** when Alex enters a shop building.

### Game Over Screen
When the player runs out of lives, a Game Over screen is displayed before returning to the Title Screen.

### Janken (Rock-Paper-Scissors) Screen
Boss fights trigger a unique UI screen where Alex faces an opponent in a Janken (rock-paper-scissors) duel. The player selects their hand gesture and the result determines the outcome of the fight.

---

## 2. HUD Analysis

The HUD is displayed exclusively on the **Pause / Shop Screen**, which appears at the bottom of the screen when the game is paused. It is not overlaid on the gameplay area.

### HUD Elements

| Element | Description |
|---|---|
| **Lives Icon** | Displays a small sprite of Alex Kidd followed by a numeric count indicating remaining lives. |
| **Score** | Shows the player's current score as a numeric value. |
| **Money (Baums)** | Displays the player's current currency (Baums), used to purchase items in shops. |
| **Inventory Slots** | A row of item slots showing currently held power-ups and items (e.g. Sukopako Motorcycle, Peddler's Bag, Canned Food). |
| **Level Indicator** | Indicates the current world/level the player is in. |

All HUD elements use the game's fixed 8x8 pixel font and a limited color palette consistent with the Master System hardware constraints.

---

## 3. UI Sprite Sheets

All sprite sheets are delivered in PNG format with transparent backgrounds and power-of-two resolutions, following the same technical standards as the rest of the project's assets.

### UI Sprite Sheet
**File:** `Alex_Kidd_in_Miracle_World_UI.png`  
**Resolution:** 256x256  
**Source:** The Spriters Resource

![UI Spritesheet](https://github.com/CtrlZ-Studios/Project-1/blob/main/Alex_Kidd_in_Miracle_World_UI.png?raw=true)

Contains all graphical elements used across the game's UI.
