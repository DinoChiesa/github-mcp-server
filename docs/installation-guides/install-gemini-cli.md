# Install GitHub MCP Server in Gemini CLI

## Prerequisites
1. [Gemini CLI](https://github.com/google-gemini/gemini-cli) installed (latest version)
2. [GitHub Personal Access Token](https://github.com/settings/personal-access-tokens/new) with appropriate scopes
3. For local installation: [Docker](https://www.docker.com/) installed and running, or [Podman](https://podman.io/) installed

## Remote Server Setup

The remote GitHub MCP server is hosted by GitHub at
`https://api.githubcopilot.com/mcp/` and supports Streamable HTTP
protocol. Gemini CLI supports OAuth for remote servers generally, but only PAT
authentication for GitHub specifically.

### Remote Server Configuration

Gemini CLI supports HTTP Streamable MCP servers with a `httpUrl` field.
Modify the settings.json file in your ~/.gemini directory to look like this:

```json
{
  ...
  "mcpServers": {
    "github": {
      "httpUrl": "https://api.githubcopilot.com/mcp/",
      "headers": {
        "Authorization": "Bearer ${GITHUB_PERSONAL_ACCESS_TOKEN}"
      }
    }
  },
  ...
}
```

To use this, you must have provisioned a GitHub Personal Access Token, and you must set
a line in the `~/.gemini/.env` file like so:
```
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_sampleP6mWfPfJJXshZvgakzK0qIit63q
```

Your full `~/.gemini/.env` file will probably have other entries, for example:
```
GOOGLE_CLOUD_PROJECT=my-gcp-project
GEMINI_API_KEY=AIzSamplelBQGwHw-62R598eI-HFOWd4Ol847g
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_sampleP6mWfPfJJXshZvgakzK0qIit63q
```


## Local Server Setup

### Docker/Podman Installation

**Prerequisite**: You must have docker or podman installed in order to run the container image.

1. Explicit reference to an environment file:

   Modify the settings.json file in your ~/.gemini directory to look like this:

   ```json
   {
     "mcpServers": {
       "github": {
         "command": "podman",
         "args": [
           "run",
           "-i",
           "--rm",
           "--env-file",
           "/path/to/github/env/file",
           "ghcr.io/github/github-mcp-server"
         ]
       }
     }
   }
   ```

   And in the file `/path/to/github/env/file` (usually it is something more like `/home/myself/.github-env`),
   you must have your GitHub Personal Access Token:
   ```
   GITHUB_PERSONAL_ACCESS_TOKEN=ghp_sampleP6mWfPfJJXshZvgakzK0qIit63q
   ```

2. Implicit use of the Gemini .env environment file

   Modify the settings.json file in your ~/.gemini directory to look like this:

   ```json
   {
     "mcpServers": {
       "github": {
         "command": "podman",
         "args": [
           "run",
           "-i",
           "--rm",
           "-e",
           "GITHUB_PERSONAL_ACCESS_TOKEN",
           "ghcr.io/github/github-mcp-server"
         ]
       }
     }
   }
   ```

   And in the file `~/.gemini/.env`
   you must have your GitHub Personal Access Token:
   ```
   GITHUB_PERSONAL_ACCESS_TOKEN=ghp_sampleP6mWfPfJJXshZvgakzK0qIit63q
   ```


### To use the Prebuilt Server

You must build github-mcp-server from the golang source, then either install it
into a directory which is referenced in your PATH, or specify the full path for
the command.

Then, modify the settings.json file in your ~/.gemini directory to look like this:

```json
{
  "theme": "Default",
  "selectedAuthType": "oauth-personal",

  ...other settings...

  "mcpServers": {
    "github": {
      "command": "/path/to/github-mcp-server",
      "args": ["stdio"]
    }
  },
  ...
}
```

To use this, you must have provisioned a GitHub Personal Access Token, and you must set
a line in the `~/.gemini/.env` file like so:
```
GITHUB_PERSONAL_ACCESS_TOKEN=ghp_sampleP6mWfPfJJXshZvgakzK0qIit63q
```

## Verification After installation

Start Gemini CLI, and press ctrl-T to verify the Github MCP server is available and "green".

## Troubleshooting

### General Issues
- **Invalid JSON**: Validate with [jsonlint.com](https://jsonlint.com)
- **Authentication failures**: Verify PAT has correct scopes and hasn't expired

### Remote Server Issues
- **Connection errors**: Check firewall/proxy settings for HTTPS connections
- **Streamable HTTP not working**: Ensure you're using the correct `httpUrl` field format

### Local Server Issues
- **Docker errors**: Ensure Docker Desktop is running
- **Image pull failures**: Try `docker logout ghcr.io` then retry
- **Docker not found**: Install Docker Desktop and ensure it's running

## Important Notes
- **Remote server URL**: `https://api.githubcopilot.com/mcp/`
- **Container image**: `ghcr.io/github/github-mcp-server` (official and supported)
- **Gemini limitations**: versions of Gemini CLI prior to 0.1.18 may not apply environment variables correctly for the remote server
