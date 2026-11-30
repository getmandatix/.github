## Mandatix

**Code review for what your AI agents are allowed to do.**

Adding an MCP server is a one-line JSON change that can give every agent a shell,
a new outbound endpoint, or an unpinned package. Mandatix makes those changes
visible in pull requests and on developer machines, and checks them against your
policy. Secrets never leave your machine.

```sh
npx mandatix scan --machine        # what can the AI tools on this laptop reach?
npx mandatix diff --base main      # what does this PR change?
```

- **[mandatix](https://github.com/mandatix/mandatix)**: the open-source CLI, library and GitHub Action (Apache-2.0)
- **Team plan**: org-wide inventory, drift history and alerts. [Get in touch](mailto:hello@mandatix.dev)

Security issues: please use [private reporting](https://github.com/mandatix/mandatix/security/advisories/new).
