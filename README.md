# Cable car game

A puzzle and skiing game for young children, played on a mountain of hexagons. Build a cable car from the valley to the summit, ride up, then ski down collecting coins.

Status: proof of concept with one test level.

- **Build**: tap the yellow hexagons to place pylons. The cable crosses trees and ice, but not rocks.
- **Ski**: touch where you want to go, or use the arrows. Crashes only cause a puff of snow.
- **Score**: three runs, then 1 to 5 stars, measured against the most coins anyone could collect in that many runs.
- **Names and speed**: the player's and friends' names are stored only in that browser's local storage and are never sent anywhere. The page makes no network requests.

The whole game is the single file `index.html`, with no dependencies.

## The level

The level is the text map in `LEVEL`, near the top of the script, with a key above it. `LEVEL.max` is the most coins possible in `LEVEL.runs` runs. It is a fixed number, so it must be worked out again whenever the map or the number of runs changes.

## Ideas for later

- A first stage that introduces ice, rocks and jumps one at a time
- Later levels where crashes and ice cost coins
- Middle stations, slalom gates, piste bashers and a coin-pinching yeti
