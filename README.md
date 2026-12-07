# IDPK Portal

**IDPK Portal** is an Internal Developer Portal built on [Backstage](https://backstage.io). It serves as a centralized hub for engineering teams to discover services, manage software components, run scaffolder templates, browse TechDocs, and interact with Kubernetes workloads — all in one place.

The portal is part of the **idPlatformKit** project, which provides a production-ready Backstage setup with GitHub authentication, a software catalog, a scaffolder, and search out of the box.

---

## Running it

**In the cluster (the normal way).** The [Orchestrator](https://github.com/idPlatformKit/Orchestrator) installs the portal on its kind cluster, at `https://portal.127.0.0.1.nip.io`, from the image this repository publishes: `ghcr.io/idplatformkit/portal`. Its guided install (`make setup`, then `make up`) asks for your GitHub org, creates your instances repository and walks you through the OAuth App. Nothing to build here.

**Locally, to work on the portal itself:**

```sh
yarn install
export IDPK_GITHUB_ORG=<your org> IDPK_INSTANCES_REPO=instances
yarn start
```

The frontend runs on `http://localhost:3000` and the backend on `http://localhost:7007`.

Without options, `yarn start` loads `app-config.yaml` and then `app-config.local.yaml` on top of it. Keep secrets and personal overrides in `app-config.local.yaml` (git-ignored). Don't start with `--config app-config.local.yaml` alone: passing `--config` replaces the default files, so `app-config.yaml` is silently skipped. That's how removing a block from the local file once disabled the GitHub org import, because the committed copy in `app-config.yaml` was never loaded.

### The image

`.github/workflows/image.yaml` builds it for `linux/amd64` and `linux/arm64` on native runners, on every pull request, and publishes it on every push to `main` as `:main` and `:sha-<commit>`. To build it locally:

```sh
yarn install && yarn tsc && yarn build:backend
docker build . -f packages/backend/Dockerfile -t idpk-portal:dev
```

It runs with `app-config.yaml` and `app-config.production.yaml`, configured entirely through environment variables (listed at the top of `app-config.production.yaml`). It contains the IdPlatformKit Software Templates, not Backstage's example data, and no `*.local.yaml` file (`.dockerignore`).

### One installation, one org

Nothing in the portal names a GitHub org. The installation's org and instances repository come from `IDPK_GITHUB_ORG` and `IDPK_INSTANCES_REPO`, through the `idpk.github` config. The catalog providers read them directly. The Software Templates are catalog entities, which don't get config substitution, so they use a placeholder this repository adds, `$idpkConfig` (`packages/backend/src/modules/idpkConfigPlaceholder.ts`):

```yaml
allowedOwners:
  - $idpkConfig: github.org
```

**First attempt: `$text`.** Backstage's built-in `$text` placeholder reads a file next to the entity, so the plan was to mount the values as files. It only works for URL locations: for the templates, loaded from local files, the catalog logged `Placeholder $text could not form a URL out of /app/templates/...` and failed to process both templates.

### Sign-in asks for `public_repo` and `workflow`

The templates open pull requests and create repositories with the signed-in user's token, which needs `public_repo`, plus `workflow` to push a new app's CI (`.github/workflows/`). The image requests both at sign-in (`additionalScopes` in `app-config.production.yaml`), so GitHub's consent screen lists it.

**Why not later, only when a template runs.** That's what the templates' `requestUserCredentials` is meant to do, and it worked with the first OAuth App. With the OAuth App created for a new org, the pull request failed with `Not Found` on `POST /repos/<org>/instances/git/blobs`. GitHub's response showed the token only had `x-oauth-scopes: read:user`. The portal's logs showed why: asking for the extra scope only called `/api/auth/github/refresh`, which answered `200` instead of opening GitHub's consent popup. In this version of the GitHub provider, a refresh only checks the requested scopes when the session has no refresh token. When GitHub issues expiring tokens with a refresh token, the refresh gets a new token with the sign-in scopes, and the session records the requested ones as granted. Requesting `public_repo` at sign-in avoids the problem whatever the OAuth App's token settings. Verified on the new org: signed out and back in, the consent screen listed public repositories, and the pull request opened.

## Configuration (`app-config.yaml`)

All runtime configuration lives in `app-config.yaml` at the project root. The sections below cover the key areas you will need to configure.

### GitHub Integration

Used by the catalog, scaffolder, and other plugins to interact with the GitHub API on behalf of the portal.

```yaml
integrations:
  github:
    - host: github.com
      token: ${GITHUB_TOKEN}
```

Set a [GitHub Personal Access Token (PAT)](https://backstage.io/docs/integrations/github/locations#configuration) as the `GITHUB_TOKEN` environment variable before starting the app.

---

### GitHub OAuth Authentication

IDPK Portal uses GitHub as its sign-in provider. Users authenticate with their GitHub account via OAuth and are matched to a `User` entity in the catalog by their GitHub username.

#### 1. Create a GitHub OAuth App

1. Go to **GitHub → Settings → Developer settings → OAuth Apps → New OAuth App**.
2. Fill in the fields:
   | Field | Value |
   |---|---|
   | Application name | IDPK Portal (or any name) |
   | Homepage URL | `http://localhost:3000` |
   | Authorization callback URL | `http://localhost:7007/api/auth/github/handler/frame` |
3. After creating the app, copy the **Client ID** and generate a **Client Secret**.

#### 2. Configure `app-config.yaml`

```yaml
auth:
  environment: development
  providers:
    github:
      development:
        clientId: ${AUTH_GITHUB_CLIENT_ID}
        clientSecret: ${AUTH_GITHUB_CLIENT_SECRET}
        signIn:
          resolvers:
            # Match the GitHub username to a User entity in the catalog
            - resolver: usernameMatchingUserEntityName
```

> **Important:** Never hardcode `clientId` or `clientSecret` directly in `app-config.yaml`. Use environment variables (`${AUTH_GITHUB_CLIENT_ID}` and `${AUTH_GITHUB_CLIENT_SECRET}`) and keep secrets out of version control.

Set the environment variables before starting:

```sh
export AUTH_GITHUB_CLIENT_ID=your_client_id
export AUTH_GITHUB_CLIENT_SECRET=your_client_secret
export GITHUB_TOKEN=your_pat_token
yarn start
```

#### 3. How it works

- **Backend**: `@backstage/plugin-auth-backend` and `@backstage/plugin-auth-backend-module-github-provider` are registered in `packages/backend/src/index.ts`. They handle the OAuth callback and issue a Backstage session token.
- **Frontend**: `packages/app/src/App.tsx` renders a `SignInPage` wired to `githubAuthApiRef`, which initiates the GitHub OAuth flow when the user lands on the portal.
- **Sign-in resolver**: `usernameMatchingUserEntityName` maps the authenticated GitHub username to a `User` entity in the software catalog. Ensure your catalog contains matching `User` entities (see `examples/org.yaml`).

#### Optional settings

```yaml
auth:
  providers:
    github:
      development:
        # Uncomment for GitHub Enterprise
        # enterpriseInstanceUrl: ${AUTH_GITHUB_ENTERPRISE_INSTANCE_URL}

        # Uncomment to set how long a user session lasts
        # sessionDuration: { hours: 24 }
```

---

### Guest Provider (Development Only)

A `guest` provider is also enabled for convenience during local development:

```yaml
auth:
  providers:
    guest: {}
```

This allows unauthenticated access and should **not** be enabled in production.

---

### Catalog

The software catalog is configured to allow `Component`, `System`, `API`, `Resource`, and `Location` entity kinds. Example data is loaded from the `examples/` directory:

```yaml
catalog:
  import:
    entityFilename: catalog-info.yaml
    pullRequestBranchName: backstage-integration
  rules:
    - allow: [Component, System, API, Resource, Location]
  locations:
    - type: file
      target: ../../examples/entities.yaml
    - type: file
      target: ../../examples/template/template.yaml
      rules:
        - allow: [Template]
    - type: file
      target: ../../examples/org.yaml
      rules:
        - allow: [User, Group]
```

---

### GitHub org import

Members and teams of the [idPlatformKit](https://github.com/idPlatformKit) GitHub org are imported into the catalog as `User` and `Group` entities by `@backstage/plugin-catalog-backend-module-github-org`. Imported users are what the GitHub sign-in resolver (`usernameMatchingUserEntityName`) matches against, so nobody has to be declared by hand in `examples/org.yaml`.

```yaml
catalog:
  providers:
    githubOrg:
      id: development
      githubUrl: https://github.com
      orgs: ['idPlatformKit']
      schedule:
        initialDelay: { seconds: 5 }
        frequency: { hours: 1 }
        timeout: { minutes: 50 }
```

It authenticates with the `integrations.github` token (`GITHUB_TOKEN`), which needs the `read:org`, `read:user` and `user:email` scopes. With an expired or revoked token the import fails in the backend logs with `refresh failed, HttpError: Bad credentials`, and the catalog has no GitHub users.

**Signing in right after startup fails.** The development catalog is in-memory (`better-sqlite3`, `:memory:`), so it starts empty on every restart and GitHub users only exist once the first import has run. Signing in before that fails with *"Failed to sign-in, unable to resolve user identity"*. This happened with the initial 30-second `initialDelay`. It is now 5 seconds, and the import itself takes under a second. If it still happens, wait for `Committed 1 GitHub users` in the backend logs and retry.

A user declared both in `examples/org.yaml` and in the GitHub org is reported as a conflict (`detected conflicting entityRef user:default/<name>`): the GitHub import is the source of truth, so don't duplicate users in the example file.

---

### Software Templates

#### New Tenant (`templates/tenant/`)

Self-service entry point to the [IdPlatformKit Orchestrator](https://github.com/idPlatformKit/Orchestrator): a developer fills in a form, and the template opens a pull request adding a `Tenant` claim to [idPlatformKit/instances](https://github.com/idPlatformKit/instances). From there the platform's GitOps flow takes over: CI validates the claim against the XRDs, and once merged, Argo CD syncs it and Crossplane provisions one namespace per environment.

| Field | Becomes |
|---|---|
| Name | `metadata.name`. The namespaces are `<name>-staging` and `<name>-prod` |
| Owner group | `spec.ownerGroup`: `edit` in staging, read-only in prod. Picked among the `Group` entities imported from GitHub teams (filtered on the `github.com/team-slug` annotation) |
| Environments | `spec.environments`: staging, prod or both (the default). See the Orchestrator's [environments](https://github.com/idPlatformKit/Orchestrator/blob/main/docs/environments.md) |
| OpenBao secrets namespace + ServiceAccount | `spec.vault`, only when enabled: one KV mount per environment |

The pull request is opened **with the developer's own GitHub identity**, not a shared portal token: the `RepoUrlPicker` requests the user's GitHub OAuth token with the extra `public_repo` scope (`requestUserCredentials`), and `publish:github:pull-request` uses it. GitHub then shows who asked for the tenant.

**The GitHub org must approve the portal's OAuth App.** GitHub orgs restrict OAuth App access by default, so the first run failed on the first write, before anything was created:

```
Pull request creation failed; caused by HttpError: Although you appear to have the correct authorization
credentials, the `idPlatformKit` organization has enabled OAuth App access restrictions ...
```

An org owner has to grant access once: open `https://github.com/settings/connections/applications/<client id>` and click **Grant** next to the org under *Organization access*. The user's token stays valid, so no new sign-in is needed. Granting access to this one app is preferable to lifting the org's restrictions.

Verified end to end on the local kind cluster ([Orchestrator](https://github.com/idPlatformKit/Orchestrator) `make local-up-gitops`):

1. The template, run in the browser, opened [idPlatformKit/instances#1](https://github.com/idPlatformKit/instances/pull/1). It was authored by the signed-in user and adds `tenants/payments.yaml` (owner `checkout-engineers`, OpenBao enabled).
2. The instances CI validated the claim against the XRDs in 11 seconds.
3. After the merge, Argo CD applied the claim, and about 3 minutes later the `payments` Tenant was `Ready`: namespace, quota, limits, a default-deny NetworkPolicy, a `RoleBinding` granting `Group/checkout-engineers` the `edit` ClusterRole, and the OpenBao namespace, mount, policy and Kubernetes auth role.

Before that, a scaffolder dry run (`POST /api/scaffolder/v2/dry-run`) checked both variants (with and without OpenBao). Both produce a claim that passes `crossplane resource validate`.

The template is registered in `catalog.locations` in `app-config.yaml`. If your `app-config.local.yaml` also defines `catalog.locations`, it **replaces** the list instead of extending it (arrays aren't merged across config files), and the template won't show up.

---

#### New Postgres database (`templates/postgres-database/`)

The model for adding a service to an existing tenant:

1. **Pick the tenant and the environment.** `OwnedEntityPicker` limits the list to `Resource` entities of type `tenant` owned by your teams. The environment is staging or prod: the database lives in the namespace `<tenant>-<environment>`, which the tenant must have.
2. **Describe the service.** Here, a database name.
3. **Look it up.** `catalog:fetch` reads the tenant entity, to reuse its name (`metadata.title`) and its owner.
4. **Open the pull request.** It goes to [idPlatformKit/instances](https://github.com/idPlatformKit/instances) with your own GitHub identity, and adds two files:
   - `databases/<tenant>-<environment>/<name>.yaml`, a `PostgresDatabase` claim in the environment's namespace. The connection details land in the `<name>-conn` Secret.
   - `catalog/postgres-<tenant>-<environment>-<name>.yaml`, a `Resource` entity of type `database`, owned by the tenant's team and `dependencyOf` the tenant entity. It shows next to the tenant in the catalog graph, and its Kubernetes tab lists the database's objects.

Several databases per tenant and environment are possible. On the shared Postgres server, each one is `<tenant>-<environment>_<name>`.

Verified end to end on kind:

1. Run from the browser on `tenant-payments`, the template opened [idPlatformKit/instances#4](https://github.com/idPlatformKit/instances/pull/4), authored by the signed-in user, adding `databases/payments/orders.yaml` and `catalog/postgres-payments-orders.yaml`. The instances CI validated it.
2. After the merge, Argo CD applied the claim, and Crossplane created the `payments_orders` role and database. A login with the `orders-conn` Secret's credentials could create and write a table.
3. In the catalog, `postgres-payments-orders` is owned by `checkout-engineers` and linked both ways: `dependencyOf → tenant-payments` on the database, `dependsOn → postgres-payments-orders` on the tenant. Its Kubernetes tab lists the `PostgresDatabase`, `Role` and `Database`, with no errors.

Before that, a scaffolder dry run checked the generated files, and the claim passes `crossplane resource validate`.

The runs above predate environments (Orchestrator #63): back then a tenant had a single namespace, `payments`. With environments, both templates were run again from the browser on the test installation (org `idpk-test`, portal image `sha-b2bfdca`):

1. New Tenant opened [idpk-test/instances#4](https://github.com/idpk-test/instances/pull/4): `payments`, owned by `team-a`, `environments: [staging, prod]`, OpenBao enabled. After the merge, Crossplane created `payments-staging` (Pod Security `baseline`) and `payments-prod` (`restricted`).
2. New Postgres database opened [idpk-test/instances#5](https://github.com/idpk-test/instances/pull/5): `db-payments` in `staging`, as `databases/payments-staging/db-payments.yaml` with `catalog/postgres-payments-staging-db-payments.yaml`. The database became `Ready`, with its `db-payments-conn` Secret in `payments-staging`.

The instances CI validated both pull requests. The `payments` Tenant itself stayed not `Ready` until its prod OpenBao mount was fixed by hand: provider-vault had created it, then tried to create it again (Orchestrator #16, unrelated to the templates).

#### New app (`templates/app/`)

Creates the repository of a new app, from [app-template-go](https://github.com/idPlatformKit/app-template-go): a Go REST API with a Postgres database, its `app.yaml` (the spec of an [`App`](https://github.com/idPlatformKit/Orchestrator/blob/main/docs/compositions/app.md)), and the CI that deploys it.

1. **Pick the tenant and name the app.** The tenant is one of yours (`OwnedEntityPicker`). The name is the app's and its repository's.
2. **Fetch the skeleton.** `fetch:plain` copies app-template-go's `main` as it is.
3. **Fill in what's specific to the app.** `fetch:template` replaces three files: `app.yaml` with the app's `name`, `.idpk/config.yaml` with its `tenant`, and `catalog-info.yaml`, a `Component` owned by the tenant's team that `dependsOn` the tenant entity. Its Kubernetes tab selects `platform.idplatformkit.io/app=<name>`, and it links to the app's staging and prod URLs.
4. **Create the repository** in the installation's org, public, with your own GitHub identity and the topic `idplatformkit-app`. Its first commit holds the name and the tenant together: the CI deploys on the first push, and would otherwise deploy under the skeleton's name, `app`.
5. **Register it in the catalog**, so it shows right away. The `apps` catalog provider then finds every repository of the org with the topic, and keeps the app in the catalog across restarts (the catalog is rebuilt from its providers).

From there, the app's own CI takes over: it builds the image and opens `Deploy <name> to <tenant>-staging` on the instances repository, authored by the installation's deployer GitHub App. The org needs that App once ([app-template-go's setup](https://github.com/idPlatformKit/app-template-go#setting-it-up)); the template doesn't set anything on the repository, so the user's token needs no more than `public_repo` and `workflow`.

**Why the tenant is in a file.** It first was a repository variable, `IDPK_TENANT`, that `publish:github` can set (`repoVariables`). Creating a variable needs the `repo` scope with an OAuth token, which also grants every private repository the user can reach. Reading it from `.idpk/config.yaml` keeps the scopes to public repositories (app-template-go#2).

Verified end to end on kind, on the test installation (org `idpk-test`), with a portal built from this template:

1. Run from the browser with tenant `demo` and name `notes`, the template created [idpk-test/notes](https://github.com/idpk-test/notes): public, topic `idplatformkit-app`, `name: notes` in `app.yaml`, `tenant: demo` in `.idpk/config.yaml`.
2. Its first CI run passed (test, image, deploy-staging) and opened [idpk-test/instances#10](https://github.com/idpk-test/instances/pull/10), `Deploy notes to demo-staging`, authored by the deployer App, adding `apps/demo-staging/notes.yaml` with the image by digest.
3. The `apps` provider found the repository (`Read 3 GitHub repositories (1 matching the pattern)`), and the `notes` Component's Kubernetes tab lists the app's objects.
4. 25 seconds after the merge, the `App` was `Ready` in `demo-staging`, and `https://notes-demo-staging.127.0.0.1.nip.io/items` stored and returned an item.

---

### Kubernetes: each tenant's resources

Every tenant has a `Resource` entity of type `tenant` (for example `tenant-payments`), owned by its GitHub team. Its **Kubernetes** tab lists everything Crossplane composed for it:
- the `Tenant` itself;
- its `ResourceQuota`, `LimitRange`, `NetworkPolicy` and `RoleBinding`;
- the OpenBao resources: `VaultNamespace`, `Mount`, `Policy`, auth `Backend`, `AuthBackendConfig` and `AuthBackendRole`, kept in the platform's `idpk-tenants` namespace.

They span the tenant's namespaces (`<tenant>-staging`, `<tenant>-prod`), since they're selected by label.

Database entities (type `database`) get the same tab, listing their `PostgresDatabase` and its `Role` and `Database`.

How the pieces fit:

- **Entities**: they live in [idPlatformKit/instances](https://github.com/idPlatformKit/instances) under `catalog/<tenant>.yaml`, next to the claim in `tenants/<tenant>.yaml`. The New Tenant template opens both files in the same pull request. The `github` catalog provider (`@backstage/plugin-catalog-backend-module-github`) discovers `catalog/*.yaml` on `main` every 5 minutes.
- **Selection**: each entity carries `backstage.io/kubernetes-label-selector: crossplane.io/composite=<tenant>`, a label Crossplane puts on the Tenant and on everything it composes. There's no namespace annotation: the `Tenant` is cluster-scoped, so a namespaced lookup would miss it.
- **Custom resources**: NetworkPolicies, RoleBindings, the platform's XRs and the Vault managed resources aren't in the plugin's default object types, so they're listed in `kubernetes.customResources`.
- **Cluster access**: the local kind cluster from [Orchestrator](https://github.com/idPlatformKit/Orchestrator) is read through its read-only `backstage-reader` ServiceAccount, which has no access to Secrets. Export its URL and token before `yarn start`:

  ```sh
  eval "$(make -C ../Orchestrator -s backstage-token)"   # sets K8S_CLUSTER_URL and K8S_CLUSTER_TOKEN
  yarn start
  ```

  `skipTLSVerify: true` is there because kind's API server uses a self-signed certificate. That's local only.

Verified against the kind cluster, first through the backend API (`POST /api/kubernetes/services/tenant-payments` returned the 11 objects listed above, with no errors), then in the browser, where the Kubernetes tab of `tenant-payments` shows all of them. A scaffolder dry run of the template produces the entity file next to the claim.

---

### TechDocs

TechDocs are built locally using Docker:

```yaml
techdocs:
  builder: 'local'
  generator:
    runIn: 'docker'
  publisher:
    type: 'local'
```

For production, switch to an external builder and a cloud storage publisher (GCS or S3). See the [TechDocs deployment guide](https://backstage.io/docs/features/techdocs/how-to-guides#how-to-migrate-from-techdocs-basic-to-recommended-deployment-approach).

---

### Admin page (`/admin`, platform admins only)

Members of the installation org's `platform-admins` team get an **Admin** entry in the sidebar, with:

- the installation: its GitHub org, its instances repository, the portal's image;
- the tools behind the platform and how to sign in to each (Argo CD, OpenBao, Dex, kubectl), from `idpk.admin.tools`;
- every Argo CD Application with its health, sync status, chart or path, revision and last sync.

The backend plugin `idpk-admin` (`packages/backend/src/plugins/admin/`) checks on every request that the signed-in user's ownership includes `idpk.admin.group` (`group:default/platform-admins`, the team as imported from GitHub), and answers `403` otherwise; the sidebar asks it (`/access`) whether to show the entry. It reads the Applications with the same identity as the Kubernetes plugin, the read-only `backstage-reader` ServiceAccount: the pod's token in the cluster, `kubernetes.clusterLocatorMethods[0]`'s token with `yarn start`.

The page itself is `packages/app/src/modules/admin/`. `PORTAL_IMAGE` (set by the Orchestrator's chart) fills in the image; with `yarn start` it shows `development`.

---

### Theme

`packages/app/src/modules/theme/` replaces Backstage's light and dark themes with IdPlatformKit's (the same values as the website, in `tokens.ts`), and `bui.css` gives Backstage UI components the same colours and fonts. The fonts are bundled.

---

### Permissions

The permission framework is enabled by default:

```yaml
permission:
  enabled: true
```

The backend loads `@backstage/plugin-permission-backend-module-allow-all-policy`, which grants access to all users. Replace this with a custom policy for production use.

---

## Environment Variables Reference

| Variable | Description |
|---|---|
| `AUTH_GITHUB_CLIENT_ID` | GitHub OAuth App Client ID |
| `AUTH_GITHUB_CLIENT_SECRET` | GitHub OAuth App Client Secret |
| `GITHUB_TOKEN` | GitHub token for the integrations (org import, entity discovery). Needs `read:org`, `read:user` and `user:email` |
| `IDPK_GITHUB_ORG` | The installation's GitHub org |
| `IDPK_INSTANCES_REPO` | The name of its instances repository |
| `PORTAL_BASE_URL` | Public URL of the portal, in the image (`https://portal.127.0.0.1.nip.io` on kind) |
| `IDPK_DOMAIN` | The installation's domain (default `127.0.0.1.nip.io`): the admin page's links to Argo CD, OpenBao and Dex, and the New app template's links to the app's staging and prod URLs |
| `BACKEND_SECRET` | Shared secret for backend service-to-service auth (production) |

---

## Project Structure

```
portal/
├── app-config.yaml          # Main configuration
├── app-config.production.yaml  # Production overrides
├── packages/
│   ├── app/                 # Frontend (React, Backstage new frontend system)
│   └── backend/             # Backend (Backstage backend-defaults)
└── examples/                # Sample catalog entities and templates
```
