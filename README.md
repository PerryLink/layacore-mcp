# layacore-mcp

`layacore-mcp` will be an MCP server that exposes Laya's typed decisions (`noul` / `choice` / `score`) to any MCP-speaking agent harness.

> **Status: work in progress.** This repository was created to claim the name. The implementation is under active development and nothing here is installable yet — there is no server to run and the tool schemas described below may change.

## Planned

- Expose three MCP tools: `noul` (yes/no, returns a calibrated probability), `choice` (pick one label from a declared set), and `score` (place a state on a declared ordered scale).
- Take the evidence and the question as tool arguments, and return structured JSON — not prose — so the calling harness can branch on the result.
- Speak MCP over stdio, so any MCP client can attach without a bespoke adapter.
- Stay transport-thin: the decision logic belongs to Laya, and this server only surfaces it.

## Related

Part of the layacore family, alongside `layacore` (the hardened decision layer) and `layacore-install` (which installs this server into a harness).

## Not here yet

No published distribution and no hosted endpoint. Nothing here is installable yet.

## License

Apache-2.0. See [LICENSE](LICENSE).
