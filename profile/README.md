# Ask the Grid

**[Ask the Grid](https://askthegrid.com) is a [Parisi Labs](https://parisi-labs.com) project.** We bring electricity prices, generation, demand, and the physical power grid together on one map so you can investigate what’s happening across North America.

[Explore the live grid](https://askthegrid.com) · [Browse the data catalog](https://askthegrid.com/catalog) · [Use the API](https://askthegrid.com/developers) · [Connect an AI assistant](https://askthegrid.com/mcp)

[![Ask the Grid map of pricing nodes and transmission lines across North America](https://askthegrid.com/site/hero-maps/north-america.webp)](https://askthegrid.com)

<sub>North American grid snapshot · [Map sources and credits](https://askthegrid.com/site/hero-maps/north-america.sources.md)</sub>

## Try a question

> When did electricity prices go negative at ERCOT’s West Hub while Houston Hub was still positive last week? Show both prices at the same dispatch time and link to the source.

Open the [ERCOT real-time price dataset](https://askthegrid.com/catalog/ercot_prices_rt) to see how the grid operator reports those prices. Each record ties a price in $/MWh to a location and a dispatch time, so you can compare the two hubs at the same instant.

## Build with Ask the Grid

Use the [API](https://askthegrid.com/developers) to bring market data into your own application, or connect an assistant through our [Model Context Protocol server](https://github.com/parisi-labs/askthegrid-mcp).

```text
https://mcp.askthegrid.com/v1/global
```

Add the URL to a client that supports Streamable HTTP and sign in with your Ask the Grid account. A free account gives you access to public grid data. See the [connection guide](https://askthegrid.com/help/mcp) for setup instructions.

---

[About the project](https://askthegrid.com/about) · [Parisi Labs on GitHub](https://github.com/parisi-labs) · [Follow @ask_the_grid](https://x.com/ask_the_grid) · [Contact us](https://askthegrid.com/contact) · [hello@askthegrid.com](mailto:hello@askthegrid.com)
