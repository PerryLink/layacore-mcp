> **This repository is retired.**
>
> The Laya project now lives at **[laya-mcp](https://github.com/PerryLink/laya-mcp)**.
>
> This repository was a name reservation and is archived for URL stability. Do not use it for new work.

# layacore-mcp

`layacore-mcp` was planned to be an MCP server that exposes Laya's typed decisions (`noul` / `choice` / `score`) to any MCP-speaking agent harness.

> **Status: retired.** This repository was created to claim the name and never contained an implementation. The planned work moved to [laya-mcp](https://github.com/PerryLink/laya-mcp).

## Planned (never implemented)

- Expose three MCP tools: `noul` (yes/no, returns a calibrated probability), `choice` (pick one label from a declared set), and `score` (place a state on a declared ordered scale).
- Take the evidence and the question as tool arguments, and return structured JSON — not prose — so the calling harness can branch on the result.
- Speak MCP over stdio, so any MCP client can attach without a bespoke adapter.
- Stay transport-thin: the decision logic belongs to Laya, and this server only surfaces it.

## Related

Part of the layacore family, alongside `layacore` (the hardened decision layer) and `layacore-install` (which installs this server into a harness). The current project is [laya-mcp](https://github.com/PerryLink/laya-mcp).

## Published packages

No functional package has been released. A name-reservation placeholder is published on npm:

- [`layacore-mcp@0.1.0`](https://www.npmjs.com/package/layacore-mcp) — a non-functional Node shim. Its npm README points to `pip install layacore-mcp`, but no `layacore-mcp` package is published on PyPI; the PyPI name is not reserved.

## Not here yet

No functional distribution and no hosted endpoint. Work on the actual project continues at [laya-mcp](https://github.com/PerryLink/laya-mcp).

## License

Apache-2.0. See [LICENSE](LICENSE).
