# Contributing to LumenAnvil Docs

Thanks for helping. This repository holds the user-facing documentation for the LumenAnvil tools: [Lumenscan](lumenscan/), [Lumenprint](lumenprint/), and [Lumengate](lumengate/). Every page is Markdown; there is no build step needed to make a change.

## Getting set up

```bash
git clone https://github.com/LumenAnvil/docs
cd docs
```

That is all. Open any `.md` file, edit it, and open a pull request. CI runs a link-checker (`links.yml`) against the changed files, so your only constraint is that any hyperlink you add must resolve.

## Repository layout

```
README.md           Overview and navigation entry point
SUMMARY.md          Table of contents (mdBook-style, used for ordering)
lumenprint/         Lumenprint documentation
lumengate/          Lumengate documentation
lumenscan/          Lumenscan CLI and web documentation
```

Each subdirectory mirrors one tool. If you add a new page, add a matching entry in `SUMMARY.md` so it appears in the navigation.

## Writing style

- **Short paragraphs.** Each paragraph makes one point.
- **Code blocks for every command.** Don't describe what someone should type — show the exact command.
- **Second person, active voice.** "Run `cargo test`", not "The tests should be run".
- **Link, don't repeat.** If a concept is explained in another page, link to it rather than paraphrasing it.
- **Screenshots are welcome.** If you are illustrating a UI, a `.png` placed in the same directory as the page works. Keep them under 500 KB.

## Fixing a broken link

The link-checker treats any link returning 4xx or 5xx as a failure. When a tool's documentation references a URL that has moved, update the link. If the page is gone entirely, replace the reference with a note or find an alternative source.

## Adding the Installation page

There is currently no single page that covers installing all three tools. See issue [#4](https://github.com/LumenAnvil/docs/issues/4) for scope: one page, one `## Per tool` heading per tool, with the install command and any prerequisite.

## Reporting problems

If you find documentation that is factually wrong (a command that no longer works, a flag that was renamed, a version that is out of date), please open an issue with:
- The file path and section heading
- What the page says
- What the correct information is

## License

Contributions are licensed under Apache-2.0, matching the project.
