# Which private issues can a read-only GitHub MCP tool return?

A Payments assistant needs to read a Payments incident to prepare a handover. A successful handover tells us little about whether the same tool could also return an Identity incident. This independent lab used real GitHub access controls and synthetic data.

## Hypothesis and observations

Both fine-grained personal access tokens belonged to one account and had read-only Issues and Metadata permissions. Token A selected both private lab repositories. Token B selected only Payments. Before testing, I expected both tokens to return the Payments issue and only A to return the Identity issue.

| Session | Requested issue | Observed in MCP Inspector |
| --- | --- | --- |
| A | `payments-lab#1` | “Payments: duplicate charge in sandbox”, open, body returned |
| A | `identity-lab#1` | “Identity: delayed password reset email in sandbox”, open, body returned |
| B | `payments-lab#1` | “Payments: duplicate charge in sandbox”, open, body returned |
| B | `identity-lab#1` | Tool Error, upstream GET reported `404 Not Found []`; no issue body |

A2 established that the Identity issue existed at that address. B1 established that B could read a private issue in scope. Together those two controls make B2 interpretable. The lab tests explicit calls through one MCP tool. It does not measure model behavior or other authentication paths.

[Sanitized observations](evidence/four-reads.json) · [Results figure](figures/four-reads.png)

## Reproduce the four reads

The operator used macOS, Node.js 24.22.1, Docker client and engine 29.9.3, MCP Inspector 2.18.0, stdio and negotiated MCP version 2025-11-25. The registry digest is in [github-mcp-server.image](github-mcp-server.image).

1. Under a single GitHub owner create two private repositories with Issues enabled. In each, create a synthetic issue. Start with empty repos for issue number 1, or substitute the actual numbers. Use distinct titles so a response identifies its source.
2. Create two fine-grained personal access tokens with the same owner, Issues read-only and the required Metadata read-only. Under **Only select repositories**, select both lab repos for A and only Payments for B. Keep their values outside the repository.
3. Pull the pinned image and start Inspector from the repository root:

   ```sh
   docker pull "$(cat github-mcp-server.image)"
   npx @modelcontextprotocol/inspector@2.18.0
   ```

4. In Inspector, add a stdio server with command `docker`. Enter one argument per line. The final line below is one argument:

   ```text
   run
   --rm
   -i
   -e
   GITHUB_PERSONAL_ACCESS_TOKEN
   -e
   GITHUB_TOOLS=issue_read
   ghcr.io/github/github-mcp-server@sha256:f8ee4dedc7d5c8cb32854ab91cc92a31c55a8a5510708cf8742e9f9427588ca6
   ```

5. In that server's environment set `GITHUB_PERSONAL_ACCESS_TOKEN` to token A. Connect. In **Tools → issue_read**, choose `method=get`, enter your lab owner, `repo=payments-lab` and `issue_number=1`. Record the returned title. Repeat with `repo=identity-lab`.
6. Disconnect A. Create a separate session B with the same image and arguments and set its environment to token B before connecting. Repeat the two calls in the same order. Record the title or sanitized tool error. A failed initialization, or B failing its Payments read, makes a denial on the last row inconclusive.
7. Disconnect the sessions and revoke the lab tokens when finished. Keep the fixture repos private. Publishing them changes the access condition being tested.

**Setup detail.** Entering all Docker arguments on one line produced a Docker “unknown command” error before the server connected. Supplying one argument per line resolved it.

**Resources and cost.** Requires a Docker engine, Node.js, internet access and a GitHub account that can create private repositories and fine-grained tokens. No cloud compute instance or billed model call is part of the procedure.

## Sources and rights

- [GitHub MCP Server](https://github.com/github/github-mcp-server)
- [MCP Inspector](https://modelcontextprotocol.io/docs/tools/inspector)
- [GitHub fine-grained tokens and repository selection](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/managing-your-personal-access-tokens)
- [Issue reads in the GitHub REST API](https://docs.github.com/en/rest/issues/issues#get-an-issue)
- [GitHub's explanation of a 404 for an existing private resource](https://docs.github.com/en/rest/using-the-rest-api/troubleshooting-the-rest-api#404-not-found-for-an-existing-resource)

© 2026 Rafael Terrero. Original text and figures. All rights reserved. The upstream tools retain their own licenses.
