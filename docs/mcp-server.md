# Errbit MCP Server

## Overview

Errbit now supports the [Model Context Protocol (MCP)](https://modelcontextprotocol.io/), enabling integration with AI agents like Claude and Cursor for automated error handling and task management.

## Enabling the MCP Server

To enable the MCP server, set the environment variable:

```bash
export ERRBIT_MCP_ENABLED=true
```

Or add it to your `.env` file:

```
ERRBIT_MCP_ENABLED=true
```

## Available Resources

### Problems
- **`problems`** - List all problems
- **`problem/:id`** - Get details for a specific problem
- **`notices/:problem_id`** - Get all notices for a problem

## Available Tools

### resolve_problem
Marks a problem as resolved.

**Parameters:**
- `problem_id` (string) - The ID of the problem to resolve

**Returns:**
```json
{
  "success": true,
  "message": "Problem resolved",
  "problem": { /* problem details */ }
}
```

### reopen_problem
Reopens a resolved problem.

**Parameters:**
- `problem_id` (string) - The ID of the problem to reopen

**Returns:**
```json
{
  "success": true,
  "message": "Problem reopened",
  "problem": { /* problem details */ }
}
```

### search_problems
Search for problems by message content.

**Parameters:**
- `query` (string) - Search query to match against problem messages

**Returns:**
```json
{
  "success": true,
  "count": 5,
  "problems": [ /* array of problem details */ ]
}
```

### list_problems
List problems with optional filtering.

**Parameters:**
- `resolved` (boolean, optional) - Filter by resolved status
- `environment` (string, optional) - Filter by environment (e.g., "production")
- `limit` (integer, optional) - Limit results (default: 20)

**Returns:**
```json
{
  "success": true,
  "count": 10,
  "problems": [ /* array of problem details */ ]
}
```

### get_problem_details
Get comprehensive details about a specific problem.

**Parameters:**
- `problem_id` (string) - The ID of the problem

**Returns:**
```json
{
  "success": true,
  "problem": { /* problem details */ },
  "notices_count": 42,
  "last_notice": "2024-06-05T10:30:00Z",
  "first_notice": "2024-06-01T14:20:00Z"
}
```

### get_problem_backtrace
Get the backtrace for the most recent notice of a problem.

**Parameters:**
- `problem_id` (string) - The ID of the problem

**Returns:**
```json
{
  "success": true,
  "problem_id": "123",
  "backtrace": [
    {
      "file": "app/controllers/users_controller.rb",
      "number": 42,
      "method": "create"
    }
  ]
}
```

## Example Usage with Claude

```
You are an Errbit MCP client. Use the available tools to:
1. List unresolved problems in production
2. Get details about the most critical problem
3. Suggest a resolution based on the backtrace
4. Automatically resolve the problem if the fix is identified
```

## Use Cases

- **Automated Error Triage** - AI agents can analyze and categorize errors
- **Smart Resolution** - Automatically resolve known errors with established solutions
- **Documentation Generation** - Generate error reports and documentation
- **Root Cause Analysis** - Use AI to analyze backtraces and identify root causes
- **Notification & Escalation** - Route critical errors to appropriate team members

## Security Considerations

The MCP server inherits authentication from your Errbit Rails application. Ensure:
- The MCP server only runs in trusted environments
- Access to the MCP server is restricted to authorized AI agents
- Consider implementing additional authentication tokens for MCP communication

## Troubleshooting

If the MCP server doesn't start:
1. Check that `ERRBIT_MCP_ENABLED` is set correctly
2. Verify the `model_context_protocol` gem is installed: `bundle install`
3. Check Rails logs for any initialization errors
4. Ensure MongoDB and Mongoid models are properly loaded

## References

- [Model Context Protocol](https://modelcontextprotocol.io/)
- [Ruby MCP SDK](https://github.com/modelcontextprotocol/ruby-sdk)
- Issue: https://github.com/errbit/errbit/issues/2621
