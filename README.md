# Space shooter

An arcade space shooter for the browser. You fly over a rainy neon-noir megacity at night. All graphics are generated in code (vector outlines with computed lighting), and all sounds and the post-punk soundtrack are synthesised. The sound button switches between music and effects, effects only, and off. The whole game is in `index.html`: no build step and no dependencies.

One or two players. Six bosses, one per sector: Mothership, Night manta, Iron crab, The watcher, Star serpent and Sun fortress. From sector 7 they return with extra attacks. There are eight color schemes, and they repeat from sector 9.

## Controls, one player

| Action | Keyboard | PS4 DualShock 4 | Touch or mouse |
| --- | --- | --- | --- |
| Move | Arrows or WASD | Left stick or D-pad | Drag |
| Fire | Space | ✕, □, R1 or R2 | Automatic while dragging |
| Bomb | B | ○ or △ | Second finger or right click |
| Pause | P or Esc | OPTIONS | Pause button |

## Controls, two players

| Connected | Player 1 | Player 2 |
| --- | --- | --- |
| Two controllers | First controller | Second controller |
| One controller | Keyboard | Controller |
| None | WASD, Space, E for bomb | Arrows, Enter, right Shift for bomb |

## Tablets and phones

Choose the touch style in the menu:

- Joystick: an on-screen stick, a fire button and a bomb button. With two players on one tablet, each gets a stick and a bomb button, and firing is automatic.
- Drag the ship: slide a finger to fly, with automatic firing. Use a second finger for a bomb. With two players, each uses one half of the screen and double taps for a bomb.

A player who holds a controller gets no on-screen controls.

A player who runs out of lives comes back in the next sector.

Connect the controller by USB or Bluetooth (hold SHARE + PS until the light flashes), open the game, then press any button so that the browser detects it. Vibration works only in browsers that support it.

## Play locally

Open `index.html` in a browser.

To practise a boss, start at its sector: add `#sector-4` to the address, then press Play.

## Put it online with GitHub Pages

In the repository, go to Settings > Pages, choose "Deploy from a branch", then `main` and `/ (root)`. The game will be at `https://pellarin.github.io/space-shooter/`.
