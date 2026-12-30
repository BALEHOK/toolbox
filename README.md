# [Toolbox](https://balehok.github.io/toolbox/)

I’m Alex Shukletsov. I built these tools to make my day a little easier.

- [LyraDraw](https://balehok.github.io/toolbox/lyradraw.html) helps you draw how things fit together.
- [Cove](https://balehok.github.io/toolbox/cove.html) lets you share files and notes over your home network.
- [Aircast](https://balehok.github.io/toolbox/aircast.html) shows your iPhone or Mac screen on a Windows PC.

## Preview and publish

Open `index.html` in a browser. All four pages share `style.css` and use relative paths. Fonts, illustrations and screenshots live in `assets/`. There is no build step, JavaScript or package manager.

For GitHub Pages, publish from the root of `main` using [Deploy from a branch](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site). Keep `.nojekyll` in the root.

## Update a release

- Edit the project’s HTML file. Link directly to the download for each supported platform in the app’s own public repository, and link to that repository for source code. LyraDraw uses files in [its release directory](https://github.com/BALEHOK/lyradraw/tree/main/release).
- Check the version, architecture, signing notes, installation instructions and any checksum links against the release.
- When Cove or Aircast ships, remove the corresponding “Coming soon” text in both the project page and `index.html`. Update the supported platforms in both places if they change.

DM Sans is distributed under the [SIL Open Font License](assets/OFL.txt).
