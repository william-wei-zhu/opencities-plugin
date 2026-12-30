# OpenCities

Build games, maps and apps on real cities in 3D. OpenCities has cities and national parks with their buildings, streets, water, trees and hills at their real positions. It is free and open source, and it needs no account or key.

## What you can ask

- "Make a small game where I fly a drone over Chicago."
- "Show Paris in 3D in my React app."
- "Which cities in Japan does OpenCities have?"
- "Which buildings in Chicago could I improve on OpenCities?"

## Install

In Claude Code:

```
/plugin marketplace add william-wei-zhu/opencities-plugin
/plugin install opencities-3d@opencities
```

In Codex:

```
codex plugin marketplace add william-wei-zhu/opencities-plugin
codex plugin add opencities-3d@opencities
```

## What is inside

- **Two skills:** `build-with-opencities` has the steps for building with a real city, and `contribute-to-opencities` the steps for improving the map itself.
- **One connection,** to the OpenCities server at `https://opencities.dev/api/mcp`. Its five tools only read: how to build, list places, find buildings, find something to improve, and how to contribute.

The plugin runs no programs and no hooks on your computer.

## What it sends

When a tool is used, your app sends our server what it is looking for, such as the name of a city or building. The server uses it to answer and doesn't store it. We count which tools are used and which app connects, with PostHog, an analytics service. From apps on your own computer, such as Claude Code or Codex, we also send PostHog a code made from your IP address, never the address itself, to count how many developers come back. More is on the [privacy page](https://opencities.dev/privacy).

The code that you get back uses the `opencities` package from npm, which loads the map files from OpenCities.

If you ask for help with improving the map, your app works with GitHub: it copies the public repository, and it opens an issue or a pull request under your name, only after you say yes.

## If something doesn't work

- **No tools:** check that `https://opencities.dev` opens, then connect again.
- **An empty page:** open it through a web server, such as `npx serve`. A page opened as a file does not load.
- **Anything else:** [open an issue](https://github.com/william-wei-zhu/opencities/issues).

## License

The plugin is under the MIT License. The city data is under the Open Database License, so keep the map credit visible.
