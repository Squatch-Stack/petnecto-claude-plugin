# Petnecto for Claude

A Claude plugin and plugin marketplace for [Petnecto](https://petnecto.com/): adoptable shelter pets for people and
their AI assistants. It connects Claude to Petnecto's read-only MCP server (`https://petnecto.com/mcp`) and adds a
short skill on searching well and handing people over to the shelter.

## Install in Claude Code

```
/plugin marketplace add squatch-stack/petnecto-claude-plugin
/plugin install petnecto@petnecto
```

Or connect the server directly in any MCP client: `https://petnecto.com/mcp` (Streamable HTTP, no sign-in).

## What it can do

Search adoptable pets by place, species, size, age and breed (names in any language), show photos and facts, and give
the shelter's contact details and the animal's shelter number. It cannot reserve or adopt an animal; adoption always
goes through the shelter.

Listings come from public shelter data (Taiwan today; US and Canada coming). See
[petnecto.com](https://petnecto.com/) and the `about_this_service` tool for sources and terms.

## License

MIT. Run by Squatch Stack.
