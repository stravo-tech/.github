# Stravo

**Security-first B2B software for enterprise AI workflows.**

Stravo builds zero-egress tools that connect enterprise knowledge platforms with modern AI workflows—without exposing customer data outside your cloud boundary.

## Products

| Product | Platform | Summary | Links |
| :--- | :--- | :--- | :--- |
| **MarkVault** | Confluence Cloud (`Runs on Atlassian`) | Bidirectional Confluence ↔ AI Markdown workbench: recursive page tree export (`llms.txt`, Claude/Cursor XML, `rag-chunks.jsonl`, `AI Pack .zip` with real image attachments) and safe round-trip Markdown write-back with live WYSIWYG preview. | [Website](https://markvault.stravo.dev/) · [Privacy & Security](https://markvault.stravo.dev/privacy) · [Support](https://markvault.stravo.dev/support) |

## Engineering Principles

- **Zero-egress architecture**: Native host-platform execution (e.g., Atlassian Forge) with ephemeral in-memory processing, zero external servers, and zero third-party CDNs.
- **Safe round-trip workflows**: Non-destructive defaults, live visual previews, automated risk scans, and optimistic version locking.
- **Least-privilege boundaries**: Minimum required scopes enforced strictly under the active user's access controls.

---

[stravo.dev](https://stravo.dev/) · [support@stravo.dev](mailto:support@stravo.dev)
