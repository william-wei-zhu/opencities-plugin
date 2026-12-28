---
name: build-with-opencities
description: Build a game, map, app or visualization on a real city or national park in 3D with the free opencities package. Use when someone wants a real city in three.js, React, a game, a simulation or their own page, or needs building, street and terrain data for one.
---

# Build with OpenCities

OpenCities has real cities and national parks in 3D: buildings, streets, water, trees and hills at their real positions. It is free and needs no key.

1. **Get the guide:** call the OpenCities tool `how_to_build` with the place and the way that fits. It returns the package's exact calls and a working example, so nothing has to be guessed.
   - `three`: an own game or scene
   - `react`: a React app
   - `data`: only the data, for any engine or analysis
   - `map`: a finished map on a page
2. **Find the place:** ids look like `us/chicago`. `list_places` finds them by name.
3. **Start small:** a radius of 1000 meters or less. A whole city is heavy on phones.
4. **Keep the credit visible** wherever people see the city. The data's license requires it.
5. **Open the result through a web server and look at it** before saying that it works. A page opened as a file does not load.

If the tools are not connected, install the `opencities` package from npm and read the README that comes with it.
