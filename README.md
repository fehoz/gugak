# gugak

gugak checks Markdown files for frontmatter problems and prints a short, stable report you can diff in CI.

gugak: compact md utility for frontmatter (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)
- [Releases](https://github.com/fehoz/gugak/releases)
- [Wiki](https://github.com/fehoz/gugak/wiki)

## Why

The tool exists because HTML blocks inside Markdown switch the parser into a different mode. A related trap is that CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## Usage

```sh
npx gugak input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Heading anchors differ between renderers when titles contain punctuation or emoji.
- Trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/gugak
```

No runtime dependencies. Tested with Node 20+.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--strict` | fail on the first problem instead of collecting all of them |
| `--report json` | print findings as one JSON object per line |

## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

HTML blocks inside Markdown switch the parser into a different mode. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. Fenced code blocks can use backticks or tildes, and the fence length matters. Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Setext headings (underlined with === or ---) are easy to miss with a regex.

## Example report

```
gugak: file 1: warn - HTML blocks inside Markdown switch the parser into a differe
gugak: file 2: fix - CommonMark and GitHub Flavored Markdown disagree on some lis
gugak: file 3: ok - fenced code blocks can use backticks or tildes, and the fenc
gugak: file 4: fix - heading anchors differ between renderers when titles contain
gugak: file 5: warn - trailing double spaces create hard line breaks that editors 
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Findings are sorted so output is stable. Defaults are strict; flags relax them.

## Changelog

- unreleased: initial version.
