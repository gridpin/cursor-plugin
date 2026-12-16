# GridPin Offline Geocoder for Cursor

**Countries:** Australia, Belgium, Brazil, Canada, Czechia, France, Germany, Italy, Mexico, Netherlands, New Zealand, Poland, Portugal, Serbia, Spain, United States. For addresses in other countries there are no answers.

Geocode addresses to coordinates and back on your own machine. GridPin reads one downloadable file per country, so there is no API key and no rate limit, and your addresses are not sent to a geocoding service.

The plugin adds the GridPin MCP server with six tools (`list_countries`, `download_sheet`, `geocode`, `reverse`, `batch`, `extract_addresses`), a skill that tells the agent when to use them and how to read an answer, and a rule that prefers them to an online geocoding API.

Try it after installing:

> Geocode the addresses in `customers.csv` and add latitude and longitude columns. Tell me which rows are only street-level.

## Requirements

- [`uv`](https://docs.astral.sh/uv/), because the plugin starts the server with `uvx`.
- Disk space for the country files you use, from 29 MB to about 1.5 GB each. `list_countries` shows the sizes.

## What it runs, downloads and sends

- **Runs:** `uvx gridpin-mcp==0.10.0`, the open-source [GridPin MCP server](https://github.com/gridpin/gridpin/tree/main/mcp). On first start, `uv` downloads that package and its dependencies from PyPI.
- **Downloads:** when `download_sheet` is called, one country file from `dl.gridpin.dev`, checked against the SHA-256 of the release. Files are kept in `~/.cache/gridpin` unless you set `GRIDPIN_HOME` in the server's environment.
- **Sends:** the plugin has no telemetry and no account, and its tools send addresses and coordinates nowhere. The file host and PyPI see the download request itself, not your addresses. What you put in the chat reaches the model you chose, under your editor's terms.

## How to read an answer

- `precision`: `house` is the address itself, `interp` is estimated along the street, `street` and `city` are approximate.
- `weak: true`: the engine says the answer needs a check before use.
- An empty result means no answer in that country's file; GridPin does not guess.

## Also from GridPin

The command-line tool, a local server and Python and Node packages: https://gridpin.dev/from/cursor/docs. Questions and bug reports: contact@gridpin.dev.

## Licence

Apache-2.0. Country files are built from open data under their own terms: https://github.com/gridpin/gridpin/blob/main/ATTRIBUTIONS.md
