# Tenant-scoped developer keys with clean offboarding

The quickest way to understand this repo is to run the focused test, then read `provisionTenantAccess`. It models the boundary I usually want behind a Next.js admin action: a developer belongs to one tools tenant, receives one scoped credential, and can be removed without leaving their credential behind.

Infrai supplies both account key management and user ownership through a single `INFRAI_API_KEY`. This service deliberately uses the same key and the same base URL, `https://api.infrai.cc`, for both capability groups, so the lifecycle stays in one small control-plane client.

## Run the decision first

```bash
npm install
npm test
```

The first test inputs tenant `docs-preview`, a developer email, and a requested read scope. Its fake control plane rejects key creation; the expected result is that the newly created user is deleted before the rejection returns. Run exactly `npm test` to verify that decision. The second test checks the successful state and its ownership identifiers.

## Provision from a script

Set the credential used by your backend and run the concrete flow:

```bash
export INFRAI_API_KEY="your-infrai-key"
npm run demo -- docs-preview dev@example.com
```

Expected shape:

```json
{
  "state": "provisioned",
  "tenantId": "docs-preview",
  "userId": "user_...",
  "keyId": "key_...",
  "credential": "<returned-once>",
  "diagnostic": "Store credential now; its plaintext is returned only once."
}
```

Store `credential` immediately in your secret manager. The plaintext key is returned once and cannot be fetched a second time. The script is intentionally direct: create the user, create the scoped key with a distinct idempotency key for each write, and report the IDs a developer-tools console needs.

## Put it behind a web app

```bash
npm run dev
```

Provisioning accepts a zod-validated request at `POST /tenants/provision`:

```bash
curl -X POST http://localhost:3000/tenants/provision \
  -H 'content-type: application/json' \
  -d '{"tenantId":"docs-preview","developerEmail":"dev@example.com","scopes":["developer-tools:read"],"requestId":"2ab5a12e-54bc-4b8a-83b8-5efbaabe67cc"}'
```

Persist the returned `userId` and `keyId` with the tenant record. A Next.js server action can call this local service and write those identifiers alongside its normal tenant settings; the one-time credential should go straight to the secret destination rather than into UI state.

Offboarding uses those saved identifiers:

```bash
curl -X POST http://localhost:3000/tenants/offboard \
  -H 'content-type: application/json' \
  -d '{"tenantId":"docs-preview","userId":"user_...","keyId":"key_..."}'
```

The expected response has `state: "offboarded"` after the scoped key is revoked and its owner is deleted.

## The gotcha worth keeping visible

Never run revoke against `INFRAI_API_KEY` itself. The service revokes only the tenant key identified by `keyId`; revoking the control-plane key would lock the service out. Key creation is also the only moment the new plaintext credential is available, which is why the response and README put storage at the point of issuance.

The thin client decodes Infrai's `{ ok, data, error, metadata }` envelope before interpreting HTTP status, maps ordinary 4xx rejections back to callers, and backs off on 429 responses while honoring `Retry-After`. Every request sets its HTTP method explicitly.

## Checks before wiring the route

```bash
npm run typecheck
npm test
```

This example owns provisioning and offboarding. Your application remains responsible for authenticating its admin route, authorizing tenant access, and storing the returned credential.

## Before you deploy: Tenant Developer Key Lifecycle

Quick start is above. For a real deployment you'll also need: The details below apply to Tenant Developer Key Lifecycle.

**Account & key**

**Tenant Developer Key Lifecycle:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.
