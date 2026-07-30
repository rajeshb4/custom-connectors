# Power Automate Custom Connector — GitHub Issues

A custom connector that lets Power Automate flows and Power Apps list, create, and
retrieve GitHub issues. Built as a portfolio sample demonstrating custom connector
authoring (OpenAPI 2.0 / Swagger) for Power Platform ALM and DevOps integration
scenarios.

## Why this exists

Power Platform ALM often needs to bridge into engineering tooling — filing a
GitHub issue automatically when a flow detects a failure, or syncing incident
tickets between a service desk and a dev backlog. This connector is a minimal,
readable example of that bridge.

## What's included

| File | Purpose |
|---|---|
| `apiDefinition.swagger.json` | OpenAPI 2.0 definition — the actual connector contract (operations, parameters, schemas) |
| `apiProperties.json` | Connector branding/metadata required by the platform |
| `settings.json` | Config file used by the `paconn` CLI to push the connector to an environment |

## Operations exposed

- **ListIssues** — `GET /repos/{owner}/{repo}/issues` — list issues, filterable by state
- **CreateIssue** — `POST /repos/{owner}/{repo}/issues` — create a new issue
- **GetIssue** — `GET /repos/{owner}/{repo}/issues/{issue_number}` — fetch a single issue

These map directly to GitHub's REST API v3 issues endpoints.

## Authentication

The connector uses a simple API key scheme (`Authorization` header) rather than
full OAuth, to keep the sample small. In practice you'd supply a GitHub
Personal Access Token with `repo` scope, formatted as:

```
Bearer <your_personal_access_token>
```

For a production connector, GitHub also supports OAuth2 app registration —
that would replace the `api_key` security definition with an `oauth2` one.

## Importing into Power Platform

**Option A — Power Apps / Power Automate portal (no tooling required)**
1. Go to **Data → Custom connectors → New custom connector → Import an OpenAPI file**
2. Upload `apiDefinition.swagger.json`
3. On the **Security** tab, confirm the API key auth type and set the parameter label (e.g. "GitHub Token")
4. Test the `ListIssues` operation against a real repo you own

**Option B — `paconn` CLI (source-controlled, repeatable)**
```bash
pip install paconn
paconn login
paconn create --api-def apiDefinition.swagger.json --api-prop apiProperties.json --secret <client-secret-if-oauth>
```
I'm not fully certain the exact current flag names/behavior of `paconn create`
match this — Microsoft has changed the CLI's options over time, so verify
against the current [Power Platform CLI / paconn docs](https://learn.microsoft.com/connectors/custom-connectors/paconn-cli)
before relying on this in an interview or demo.

## Example flow usage

Once imported, a Power Automate flow can:
1. Trigger on a Dataverse row change, Teams message, or scheduled check
2. Call **CreateIssue** with a dynamic title/body built from flow data
3. Post the returned `html_url` back to a Teams channel or email

## Notes for reviewers

This is a sample/portfolio artifact, not a production connector — there's no
OAuth flow, rate-limit handling, or pagination beyond `per_page`. Those would
be the natural next additions if extending this for real use.
