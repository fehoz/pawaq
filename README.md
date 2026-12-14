# pawaq

Need code fence for Markdown files without pulling in a framework? pawaq does that one job in plain TypeScript.

pawaq: compact md utility for code fence (typescript)

## Docs

- [Usage guide](./USAGE.md)
- [Design notes](./DESIGN.md)

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: heading anchors differ between renderers when titles contain punctuation or emoji, and trailing double spaces create hard line breaks that editors often strip.

## Install

```sh
npm install github:fehoz/pawaq
```

No runtime dependencies. Tested with Node 20+.

## Usage

```sh
npx pawaq input.md
```

Or from code:

```ts
import { run } from "./index";

const status = run(["--fix", "data.md"]);
console.log(status);
```

Exit status is 0 when every file passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--strict` | fail on the first problem instead of collecting all of them |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--fix` | write a corrected copy next to the input |

## Edge cases it handles

- Fenced code blocks can use backticks or tildes, and the fence length matters.
- Setext headings (underlined with === or ---) are easy to miss with a regex.
- CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases.

## FAQ

**What about very large inputs?**
It streams files where the format allows, so memory stays roughly flat.

**Can it run in CI?**
Yes. The exit codes are the contract; `--report json` gives machine-readable details.

**Does it change my Markdown files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.


## Limitations

It favours predictable behaviour over speed on pathological inputs.

## Contributing

Small pull requests with a test case are welcome.

## Background

Heading anchors differ between renderers when titles contain punctuation or emoji. Trailing double spaces create hard line breaks that editors often strip. Fenced code blocks can use backticks or tildes, and the fence length matters. Setext headings (underlined with === or ---) are easy to miss with a regex. CommonMark and GitHub Flavored Markdown disagree on some list and table edge cases. HTML blocks inside Markdown switch the parser into a different mode.

## Example report

```
pawaq: file 1: fix - heading anchors differ between renderers when titles contain
pawaq: file 2: ok - trailing double spaces create hard line breaks that editors 
pawaq: file 3: ok - fenced code blocks can use backticks or tildes, and the fenc
pawaq: file 4: warn - setext headings (underlined with === or ---) are easy to mis
pawaq: file 5: warn - CommonMark and GitHub Flavored Markdown disagree on some lis
pawaq: file 6: ok - HTML blocks inside Markdown switch the parser into a differe
pawaq: file 7: warn - heading anchors differ between renderers when titles contain
pawaq: file 8: ok - trailing double spaces create hard line breaks that editors 
pawaq: file 9: warn - fenced code blocks can use backticks or tildes, and the fenc
```

## Testing

The test suite feeds each edge case above through the index.ts entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.
