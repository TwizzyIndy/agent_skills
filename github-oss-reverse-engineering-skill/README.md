# GitHub OSS Reverse Engineering Skill

This skill guides an AI agent to use GitHub MCP Server for reverse-engineering research.

It is intended for cases where a researcher wants to know whether a function name, variable name, or code pattern already appears in open-source repositories related to a current project or a user-specified project.

## What it uses

- `search_repositories`
- `search_code`
- `get_file_contents`
- `list_commits`

These are real tool names from `github/github-mcp-server`.

## Main behavior

1. Infer or accept a project scope.
2. Find relevant repositories.
3. Search for the requested symbol or phrase.
4. Read matching files for context.
5. Report whether the evidence suggests the code is already open-sourced.

## Notes

- The skill is intentionally read-only.
- Repository relevance matters more than raw hit count.
- String matches alone are not enough to prove implementation reuse.

## Config examples

- Local Docker MCP: `mcp-config.example.json`
- OpenCode remote MCP: `opencode.remote-mcp.example.json`

For the OpenCode remote example, set `GITHUB_PAT` in your environment first.
