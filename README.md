# LuLu endpoint-pattern tester

**Try it: https://kevinashworth.github.io/lulu-pattern-tester/**

A quick tool for testing the "Remote address/domain" field of a rule in [LuLu](https://objective-see.org/products/lulu.html), the free macOS firewall from Objective-See. Type a pattern and a few hostnames, and it shows which names the rule would match, using the same logic as LuLu.

## Why

LuLu anchors regex patterns, so they must match the **whole** name. `zoom\.us` matches only `zoom.us`, not `us04b.zoom.us`. That's easy to miss, and a rule that silently doesn't match is hard to debug. This page shows the result as you type.

## What it covers

- **Regex box ticked:** the `pattern` is treated like LuLu does, wrapped as `^(?:pattern)$`, and is case-sensitive. Invalid regexes are flagged, because LuLu won't save them.
- **Regex box unticked:**
  - Text containing `*` is a glob: `*.zoom.us` becomes `^.*\.zoom\.us$`.
  - A lone `*` or an empty field means "any endpoint".
  - Anything else is an exact, case-insensitive match.
- **URLs:** a test line that is a full URL is also checked by its host, as LuLu does.
- **Presets** for common patterns, plus a short reference on how LuLu matches, including the `log stream` command for seeing which names LuLu actually checks.

The matching logic is a JavaScript port of [LuLu](https://github.com/objective-see/LuLu)'s own code (`Rule.m`, `Rules.m`, `utilities.m`, `AddRuleWindowController.m`).

## Limitations

- The page uses JavaScript regexes; LuLu uses ICU (`NSRegularExpression`). They agree on everyday syntax, but ICU-only features such as `\Q…\E` or possessive quantifiers (`a*+`) aren't supported here.
- CIDR and IP ranges aren't simulated.

## Running it locally

It's a single `index.html` with no build step. Open it in a browser. It loads [Preact](https://preactjs.com/), [htm](https://github.com/developit/htm) and [Simple.css](https://simplecss.org/) from a CDN, so it needs an internet connection.

## Not affiliated

This is an independent tool that I whipped up with some help from an LLM. It isn't affiliated with or endorsed by Objective-See.
