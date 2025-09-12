# list-mcp

Curated awesome-lists accessible via CLI and MCP server

## install

```
npm install -g list-mcp
```

## usage

### CLI

```bash
# List available awesome lists
list-mcp browse

# Search for a specific topic
list-mcp search rust

# Get a specific list
list-mcp get awesome-rust

# Show details for a list item
list-mcp show awesome-rust actix-web
```

### MCP Server

Add to your MCP client configuration:

```json
{
  "mcpServers": {
    "list-mcp": {
      "command": "npx",
      "args": ["list-mcp", "serve"]
    }
  }
}
```

Use the tools in your MCP client:

```typescript
// Available tools:
// - search_lists: Find lists by keyword
// - get_list: Retrieve a specific awesome list
// - browse_categories: List all available categories

const result = await use_mcp_tool("list-mcp", "search_lists", {
  query: "machine-learning"
});
```

## license

MIT
<!-- fix nit -->
<!-- fix todo -->
