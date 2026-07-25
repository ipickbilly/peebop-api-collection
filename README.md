# Peebop API Collection

Bruno / OpenCollection request collection for the Peebop platform API. Use it to explore, test, and document endpoints across auth, users, areas, products, carts, orders, promotions, and credit management.

## Prerequisites

- [Bruno](https://www.usebruno.com/) (desktop or CLI)
- Access to a Peebop API environment (`baseUrl`)
- Firebase credentials for the target environment (admin, consumer, or vendor)

## Getting started

1. Clone this repository.
2. Open the folder in Bruno (**Open Collection** → select this repo root).
3. Set collection / environment variables (see below).
4. Run a Firebase login request under `Auth/` to obtain a token, then use authenticated endpoints.

Collection config lives in [`opencollection.yml`](./opencollection.yml). Requests inherit bearer auth from the collection by default.

## Environment variables

Configure these in Bruno (collection variables or an environment under `environments/`):

| Variable | Purpose |
|----------|---------|
| `baseUrl` | Peebop API base URL (e.g. `https://api.example.com`) |
| `userToken` | Bearer token for authenticated requests |
| `googleApiKey` | Firebase Identity Toolkit API key (login requests) |
| `userId` / `vendorId` / `orderId` / `productId` / `areaId` / `ruleId` / … | Path params used by individual requests |

**Do not commit secrets.** Keep tokens, API keys, and passwords in local Bruno environments or your secret store—not in YAML checked into git.

## Auth flow

1. Run one of:
   - `Auth/Admin Login - Firebase`
   - `Auth/Consumer Login - Firebase`
   - `Auth/Vendor Login - Firebase`
2. Copy the Firebase `idToken` into `userToken` (or the collection bearer token).
3. Call protected routes; they use `auth: inherit` with bearer auth.

Other auth folders:

- **User Auth** — register and `GET /api/v1/auth/me`
- **Role Management** — create/update/enable/disable roles and permissions

## Collection structure

```
├── Auth/                 # Firebase login, user auth, roles
├── Users/
│   ├── Account/          # Profile get/update, deactivate, delete
│   ├── Customers/        # Customer CRUD / index
│   └── Vendors/          # Vendor CRUD, online status, location
├── Areas/                # Geo areas, KML upload, point lookups
├── Products/             # Products and images
├── Carts/                # Cart view, add/update/remove/clear
├── Orders/               # Create, lifecycle, vendor & admin flows
├── Promotions/           # Discount rules and promo codes
├── Credit Management/    # Balance, top-up, transactions, reconcile
├── environments/         # Local Bruno environments (gitignored secrets)
├── docs/                 # Process docs
└── opencollection.yml    # Collection metadata and defaults
```

### Endpoint groups (summary)

| Folder | Examples |
|--------|----------|
| **Auth** | Firebase sign-in, register, `/auth/me`, role CRUD |
| **Users** | Profiles, customers, vendors (online/location/toggle) |
| **Areas** | Index, create, KML import, areas containing a point |
| **Products** | Index, create/update, cover & product images |
| **Carts** | View cart, add/update/remove item, clear |
| **Orders** | Create, accept/reject, delivery confirm/dispute, vendor & admin views |
| **Promotions** | Discount rules, promo codes, toggle active |
| **Credit Management** | Balance, voucher top-up, transactions, reconcile |

Most Peebop routes follow `/api/v1/...`. Paths and sample bodies are defined in each request’s `.yml` file.

## Running requests

- **Bruno UI:** select a request and send.
- **Bruno CLI** (optional):

  ```bash
  bru run --env <environment-name>
  ```

Use path-parameter variables (e.g. `{{orderId}}`) before calling resource-specific endpoints.

## Contributing

1. Follow the branching and commit conventions in [`docs/GITHUB-SOURCE-CONTROL-QUALITY-PROCESS.md`](./docs/GITHUB-SOURCE-CONTROL-QUALITY-PROCESS.md).
2. Add new requests as OpenCollection YAML under the matching folder; include a `folder.yml` when creating a new folder.
3. Prefer `{{baseUrl}}` and shared variables over hardcoded hosts.
4. Never commit live tokens, passwords, or API keys.

## Related docs

- [GitHub source control quality process](./docs/GITHUB-SOURCE-CONTROL-QUALITY-PROCESS.md)
