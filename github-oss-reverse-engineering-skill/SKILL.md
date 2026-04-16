---
name: github-oss-reverse-engineering-skill
description: Search related GitHub repositories for symbols and inspect matches with GitHub MCP.
compatibility: opencode
---

# GitHub OSS Reverse Engineering

Use this skill when the user wants to check whether a function name, variable name, API shape, or implementation pattern appears in open-source GitHub repositories.

This skill is for reverse-engineering research with GitHub MCP Server using read-only search and file inspection.

## Goal

Find GitHub repositories that are relevant to:
- the current local project, or
- a repository, org, owner, package, framework, or project name provided by the user

Then search for the requested function name, variable name, symbol, or code phrase inside those repositories and report whether similar code appears to be open-sourced.

## Required MCP Server

Use GitHub MCP Server with these read-only tools:
- `search_repositories`
- `search_code`
- `get_file_contents`
- `list_commits`

Recommended minimal configuration:

```bash
github-mcp-server --read-only --tools search_code,search_repositories,get_file_contents,list_commits
```

Or with environment variables:

```bash
GITHUB_TOOLS="search_code,search_repositories,get_file_contents,list_commits" github-mcp-server --read-only
```

## Inputs

Collect or infer these inputs:
- target symbol or phrase to search for
- optional symbol type: function, variable, class, method, API path, config key
- optional project scope from the user
- optional language or technology hints
- optional file/path hints

If the user does not provide project scope, infer it from the current workspace if possible:
- repository name
- package name
- framework names
- org or owner references
- README, manifest, or remote origin details when available through the host

If project scope is still unclear, ask one short question.

## Workflow

1. Determine the search target.
Use the exact symbol first.

2. Determine repository scope.
If the user gave a repo, org, or project name, use that directly.
Otherwise, identify candidate repositories related to the current project.

3. Search candidate repositories with `search_repositories`.
Build queries from the project name, org, framework, package names, and domain keywords.
Prefer repositories that are clearly related to the current project's stack or naming.

4. Narrow to the best repositories.
Prefer repositories with strong name similarity, matching ecosystem, matching owner or org, and matching architecture.
Do not search all of GitHub first if a project-specific scope is available.

5. Search code with `search_code`.
Start with the exact symbol. Use GitHub code search qualifiers inside `query` when useful, such as:
- `repo:owner/name`
- `org:my-org`
- `user:someone`
- `language:TypeScript`
- `path:src/`

6. Read the strongest matches with `get_file_contents`.
Inspect files for context, not just string matches. Confirm whether the symbol is:
- an exact implementation match
- a naming coincidence
- a similar pattern with different naming

7. Summarize the result.
State whether the symbol or pattern appears open-sourced, where it appears, and how strong the match is.

## Search Strategy

Use this order:
- exact symbol in highly related repositories
- exact symbol in broader related repositories
- quoted multi-token phrase if applicable
- symbol plus path or language qualifiers
- fallback semantic clues from surrounding terminology if the exact symbol has no hits

Avoid overclaiming. A shared name alone is not proof of copied logic.

## Output Format

Return results in this structure:

```md
## Search Target
- Symbol: <name>
- Scope: <current project inferred scope or user-provided scope>

## Related Repositories
- <owner/repo/last commit date of repo>: <why it is relevant>

## Code Matches
- <owner/repo> `path/to/file.ext`
  - Match type: exact symbol | similar pattern | weak naming match
  - Why it matters: <short reason>

## Conclusion
- Open-source evidence: yes | no | inconclusive
- Confidence: high | medium | low
- Notes: <brief caveat>
```

## Rules

- Stay read-only.
- Prefer project-related repositories over broad GitHub-wide search.
- Use exact GitHub MCP tool names and exact parameter names.
- Use `search_repositories` before broad `search_code` when project scope is not explicit.
- Use `get_file_contents` before making any claim about implementation similarity.
- Distinguish exact symbol hits from true implementation similarity.
- If there are no relevant matches, say so clearly.

## Example Prompts

- Check whether the function `buildQueryPlan` already exists in open-source repos related to this project.
- Search GitHub for the variable `DEFAULT_PIPELINE_STAGE` in repositories related to `acme/data-platform`.
- Determine whether this API handler naming pattern is already open-sourced in repos related to our current project.
