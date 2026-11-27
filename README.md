# Snowflake Cloud Agents

**Cloud Agents** is a capability of CoCo in Snowsight. It gives each session its own cloud-based compute environment. CoCo runs inside an isolated, Snowflake-managed container, so features that used to be available only in the CoCo CLI now work in the browser.

> Cloud Agents is currently available at no additional cost. Pricing may be introduced in a future release.

## Key capabilities

| Capability | What it enables |
| --- | --- |
| **Web search** | Live web searches while answering questions or completing tasks. An ACCOUNTADMIN must enable it first. |
| **Shell command execution** | Run scripts, install packages, and use CLI tools inside the sandbox. |
| **Python script execution** | Run Python files, install dependencies, and execute multi-step agentic workflows. |

## Getting started

Open CoCo in Snowsight as usual. Every session runs in the Cloud Agents sandbox automatically, so you don't need to configure anything.

## Security and isolation

- **No change to existing grants:** Your RBAC settings stay the same, and no additional SQL access is granted.
- **Isolated execution:** Each session runs in its own container.
- **Restricted egress:** HTTPS egress is read-only and limited to an allowlist of package managers (PyPI, npm, Maven, crates.io, OS mirrors, and more).

To block all non-Snowflake egress for the whole account (ACCOUNTADMIN only):

```sql
ALTER ACCOUNT SET COCO_CLOUD_AGENTS_NON_SNOWFLAKE_EGRESS_DISABLED = TRUE;
```

## Current limitations

- No multi-agent (parallel) execution yet
- The filesystem is session-scoped and does not persist across sessions
- Not every CLI tool is supported yet

## Availability

Cloud Agents is generally available in all commercial regions on AWS, Azure, and Google Cloud. It is not available in government, FedRAMP, DoD, VPS, or China deployments.

---

Learn more: [Cloud Agents documentation](https://docs.snowflake.com/en/user-guide/cortex-code/cortex-code-snowsight/cloud-agents)
