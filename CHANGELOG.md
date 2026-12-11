# Changelog

Versions follow SemVer, newest first.

## Unreleased

Version 3.0.0. Needs gateway 3.0.0 and `mcp-platform-starter` 5.1.0 (which brings `mcp-contracts` 9.0.0; the Spring Boot parent stays at 4.1.0).
Upgrade order: the gateway first, then this server.

- Built on `mcp-platform-starter` 5.1.0 (was 4.1.0). No tool, policy or setting changed: the definition hashes and the policies hash of the manifest are the
  same as in 2.0.1, so no tool and no policy goes back to approval. The manifest gains `contractsVersion: "9.0.0"`, which is what makes the gateway send
  `resource`, `pty`, `act` and `allowedAgentClients` to the server.
- The server serves tools only: `resources/*`, `prompts/*`, `completion/*` and `logging/*` are answered with -32601, and the declaration at `initialize` lists
  tools and nothing else.
- Agents and delegated calls: a call with `pty` is judged against `allowedAgentClients` of the policy data, a human against `allowedClients`; until the
  administrator lists an agent client at the gateway, every agent call is refused with `access_denied`. Policies can read `context.principalType`.
- Operators: no environment variable is added, renamed or removed, and the `deploy/` files of 2.0.1 work as they are. Optional: `MCP_OTLP_ENDPOINT` turns on
  OpenTelemetry tracing (off by default).
- Tests: `ToolsOnlyAndAgentsTest` (the declaration, -32601, agent and delegated calls, the audit event, contradicting `pty` and `act` claims), the contracts
  version in `ManifestTest` and an agent case in the policy decision test.

## 2.0.1 - 2026-11-19

Patch release: built on `mcp-platform-starter` 4.1.0 and `mcp-contracts` 7.2.0, with newer Tomcat, Jackson, Spring, Netty, Log4j and Guava.
The tools, the policies and the configuration are unchanged since 2.0.0.

- Moved to `mcp-platform-starter` 4.1.0 (Spring Boot 4.1.0 as before; `mcp-contracts` 7.2.0 comes with the platform BOM).
- Raised Tomcat, Jackson, Spring Framework, Netty, Log4j and Guava above the versions that the Spring Boot 4.1.0 parent manages, with a
  test that keeps them from falling back (L-05).
- The release workflow refuses to publish a version whose GitHub Release or image already exists (L-02).
- The Maven cache of merge-request pipelines is separate from the cache of the main branch (L-03).
- Documentation: the release settings in CONTRIBUTING (L-01), links to the published documentation site, `AGENTS.md` for coding agents.

## 2.0.0

Major release: the policies of the server live in this repository. Built on `mcp-platform-starter` 4.0.0 and `mcp-contracts` 7.0.0.

- CC-249, the gateway connects to the server by its address: the server needs no certificate from the internal CA, no mTLS and no policy data
  address. The server serves `GET /.well-known/mcp-manifest` and takes `POST /.well-known/mcp-policy-data`; the gateway pulls the manifest and
  pushes the policy data, so the registration of the manifest from the pipeline is gone. `MCP_GATEWAY_JWKS_URI` is the public
  `https://<domain>/.well-known/mcp-jwks.json`. TLS is the author's own certificate (`MCP_TLS_CERT` and `MCP_TLS_KEY`, or `MCP_TLS_KEYSTORE`), a self-signed
  one generated once into `MCP_STATE_DIR` (its fingerprint is in the log at start), or `MCP_PLAIN_HTTP=true`. The one-time `jti` is kept in memory unless
  `MCP_REDIS_HOST` is set; the cursor key (`MCP_PAGING_CURSOR_KEY`) is kept in the state directory. Removed from the configuration and from `deploy/`:
  `MCP_GATEWAY_POLICY_DATA_URL`, `MCP_GATEWAY_TLS_NAME`, `MCP_INTERNAL_URL`, `MCP_TLS_TRUSTSTORE`, the Redis service of `compose.yaml`; `certs/` is optional.
  `deploy/README.md` has the new procedure (the author starts the server, the operator enters its address in the portal and approves the connection after
  comparing the fingerprint from the log).
- Cedar policies in `mcp-app/src/main/resources/mcp/policies/` (schema in the namespace `ServiceDesk`, `resource-types.json`, `read.cedar`,
  `update.cedar`), carried in the manifest with `policiesHash`. They replace `policies/servicedesk/` of the `mcp-policies` repository; the
  rules are the same, except what the platform now generates for every server: the call rules by group, the early check of the
  queue named by a write tool, the forbid for `restricted` queues (from `ServiceDesk::Queue.classification`, for the queue and its
  tickets) and the rule for the service account outside the queues of the user.
- A deployed server whose policies or declarations changed waits for approval in the gateway: it refuses calls (`policies_not_approved`,
  `policies_differ`) until an administrator approves the new `policiesHash`. Register the new manifest and approve before the first call.
- The queue and the ticket describe the scope `ServiceDesk::Queue/<id>` of the queue the service desk reports. The queue resolver has
  the probe, the ticket resolver the probe for a caller with no queue scope (`scopeTypes`, `probeOutsideScopes`) and hides a failure
  of the service desk like a missing ticket. The id grammar is the `idPattern` of the declared types: the `ServiceDesk*` definitions
  no longer exist in the contracts, and the tool arguments take their pattern from the declarations (`@ArgumentLimits(resourceType = ...)`).
- Removed: `MCP_POLICY_URL`, `MCP_POLICY_KEY_ID`, `MCP_POLICY_PUBLIC_KEY_FILE`, `MCP_POLICY_STATE_DIR`, the signed policy bundle and the
  `StateDirectory` of the unit. Added: `MCP_GATEWAY_POLICY_DATA_URL` (and `MCP_GATEWAY_TLS_NAME` when the host in it is not a name of the
  gateway certificate). The server connects to the gateway for the policy data with its own certificate, which now needs the usage
  `clientAuth` next to `serverAuth` (CN `mcp-servicedesk`, SAN `mcp-servicedesk.internal`).
- `deploy/` has `compose.yaml`, `mcp-servicedesk.env` and `certs/` next to the systemd files, and the procedure that adds the system
  `servicedesk` in the broker and the server `mcp-servicedesk` in the gateway without restarting anything.
- `.run/` has IntelliJ configurations for the server and for the `LocalGateway` of `mcp-platform-test`, with the policies directory and a scope mapping.

## 1.0.0 - 2026-11-04

First public release. Built on `mcp-platform-starter` 3.0.0 (contracts 6.3.2).

- MCP server for a service desk with three tools: `search_tickets` (tickets of one queue, up to 20 results), `get_ticket` and
  `add_note`. The only accepted credential type is `service-account`; access to queues comes from the gateway policy
  (`mcp-servicedesk-queue-<id>` groups) and an empty queue list in the configuration means refusal.
- Generic REST adapter: paths, query parameters, the note body and the position of every field in the JSON come from the
  `servicedesk.api` configuration, so a product can be adopted without code changes. The tests run against a stub backend.
- Tool titles are English: "Search tickets", "Get ticket", "Add note".
- Apache-2.0 licence, NOTICE (also in `META-INF` of every jar), SECURITY.md, CONTRIBUTING.md.
- CI through one script, `ci/run.sh`, for GitLab, Jenkins and GitHub Actions; the `release.yml` workflow publishes the image to
  ghcr.io and attaches the manifest and a CycloneDX SBOM to the GitHub release.
