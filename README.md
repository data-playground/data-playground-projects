# Data Playground projects

The code behind the posts on [Data Playground](https://data-playground.github.io). Each folder is a project. In a project with several posts, each post has a folder of its own.

## How a folder gets on the site

A folder at the top of this repo appears under [Projects](https://data-playground.github.io/portfolio) when its `README.md` starts with a header, within an hour of the push. The README is the text of the page. Without a header the folder is only here, and taking the header out takes the page off the site.

```yaml
---
title: Football at altitude
description: Is it harder to win up there?
tools: [Python, SQL]
topics: [ETL, Analytics]
picture: chart.png            # optional, a file in the folder
picture_alt: Points per match by altitude   # optional, what the picture shows
order: 5                      # optional, the place in the list, lowest first
---
```

- Names of folders have only letters, digits, `-`, `_` and `.`, and start with a letter or a digit.
- Data that an app or dashboard needs to run goes in a folder `data` in the project or the post, with its source in the README. GitHub takes files up to 100 MB. Only data that anyone may see.
- Start the text with a short paragraph: it stands next to the picture.
- Folders that start with `_` are ignored. Copy [`_example`](_example) to start a new one.

## License

[MIT](LICENSE). That is for the code: the data belongs to its sources, which each project names.
