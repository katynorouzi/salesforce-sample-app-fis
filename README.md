# Salesforce Accounts and Cases sample

Standalone git workspace for an OAuth-based Salesforce API adapter. The CRM project's sync button currently returns mock guidance and does not make Salesforce API calls.

## Prerequisites

- Salesforce Developer org or approved sandbox, connected app/OAuth configuration, API-enabled user, and Python/Node runtime for the chosen client.
- Redirect URI and scopes configured for the development environment; credentials stored locally outside source control.

## Quickstart

1. Create a connected app / OAuth client in the Salesforce org and configure the exact local redirect URI and minimal required scopes.
2. Store client ID, client secret (if applicable), username/instance metadata, and tokens in an ignored local environment or secret manager.
3. Complete OAuth Authorization Code with PKCE where supported for the client type; keep token exchange server-side.
4. Call Salesforce REST API with the current API version from the official release-specific documentation to list/create Account and Case records.
5. Map external IDs, handle pagination, retries, rate limits, permissions, and conflict resolution; never sync without explicit authorization.
6. Revoke test credentials and remove sample records when done.

Use https://developer.salesforce.com/docs/atlas.en-us.api_rest.meta/api_rest/ and current Salesforce OAuth documentation. This scaffold does not include provider credentials or executable sync code.
