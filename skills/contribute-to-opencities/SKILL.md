---
name: contribute-to-opencities
description: Help someone improve the OpenCities map itself, from choosing something to an open pull request. Use when they want to add a city, town, national park, building or business to OpenCities, improve or fix one that is there, or find a good first contribution.
---

# Contribute to OpenCities

OpenCities is an open-source 3D map of real cities and national parks, and anyone can improve it. Contributions are pull requests on GitHub. To use a city in someone's own game or app instead, follow `build-with-opencities`.

1. **Choose something small.** If they have no idea yet, ask which city they know well, then:
   - `list_places` shows whether the city is already on the map. If it isn't, they could add it, which is a larger job.
   - `find_work` lists named buildings there that nobody has improved yet, tallest first. Suggest two or three.
   - `find_buildings` finds one that they name, and says whether somebody has improved it.
2. **Get the instructions:** call `how_to_contribute` with the place and what they want to do.
3. **Check that you can do the work here.** It needs a computer with Git, Node 22 or later and a GitHub account. If you can't run commands, say so, and give them the text from `how_to_contribute` to paste into a coding agent such as Claude Code or Codex.
4. **Look for the same work.** Check the open issues and pull requests at https://github.com/william-wei-zhu/opencities first, so two people don't build the same thing.
5. **Follow the project's own rules.** Fork and clone the repository, then read `AGENTS.md` and do what it says. It is newer than this page, so it is right if the two disagree.
6. **Use only allowed sources.** Give a source for every height and shape, and leave out what has none. Never copy or trace from Google, Apple, Bing, Yelp or Tripadvisor.
7. **Show them the result on the running site** before anything goes public. Open an issue or a pull request only after they say yes, because both appear under their name on GitHub.

After the pull request is open, tell them that checks run on it and that a maintainer may ask for changes. Say that it is live only once it is.

If the tools are not connected, start at step 4.
