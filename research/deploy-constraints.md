# Deploy constraints: what the current pipeline requires of the build output

Research for [#26](https://github.com/codymikol/codymikol.com/issues/26) (map: #24). Researched 2026-12-13.

> **Scope note:** this covers this repo, the public `codymikol/gcp-deploy` workflow, and live HTTP behaviour only. Private repositories are deliberately excluded.

## TL;DR

- **Deploy = `gsutil -m rsync -r ./public gs://<bucket>`.** Nothing else. No build step today, and no headers, compression, or cleanup step.
- **Live traffic goes to a single small VM running Caddy**, which proxies to the GCS bucket. There's no Cloud CDN and no GCP load balancer. The Caddy config isn't in any repo.
- **Routing is plain "file at path".** `/` serves `index.html`. Any missing path returns GCS's raw XML `NoSuchKey` 404. **No SPA fallback and no custom 404 page in practice.**
- **Every file gets `Cache-Control: public, max-age=3600`** (the GCS default). Nothing is compressed.
- **Prod and staging use the same pipeline.** Only the trigger branch and the bucket differ.
- **Adding a build step is cheap.** Pass `before_run` and point `dist_directory` at the output in both workflow files. Long-cache headers, deleting stale files, and pinning a Node version would each need a change to `codymikol/gcp-deploy`.

## Sources

| Source | Ref read |
|---|---|
| `codymikol/codymikol.com` `.github/workflows/deploy_{production,staging}.yml` | `origin/main` @ `2e47327` (the **default branch is `main`**, not `master`) |
| `codymikol/gcp-deploy` `.github/workflows/gcp_bucket_rsync.yml`, `README.md` | branch `v1` @ `b2bee11` (= tag `v1.0.2`; the workflow file is identical on `main` @ `400081b`) |
| Live HTTP probes of `codymikol.com` / `staging.codymikol.com` | `curl -I`, 2026-12-13 |
| `gh secret list` on codymikol.com | names only |

## 1. Source layout and output directory

- On `main`, the deployable site is the `public/` directory: `public/index.html`, `public/assets/**` and `public/font/**`. Both workflows pass `dist_directory: './public'` (deploy_production.yml L9, deploy_staging.yml L9).
- The local `master` branch is stale. It's the pre-`public/` layout with no workflows, and `origin/master` adds only an old `gcp.yml`. **Redesign work must land on `main`.**
- What gets served is exactly the files under `public/`, at the same relative paths: `public/x/y.png` becomes `https://codymikol.com/x/y.png`.

## 2. Build step

- **There isn't one today.** Neither workflow passes `before_run`, so it falls back to its default, `echo "No before run command specified :D"` (gcp_bucket_rsync.yml, `inputs.before_run`).
- The reusable workflow already has a hook for one. Its steps run in this order on `ubuntu-latest`:
  1. `actions/checkout@v4`
  2. `before_run` (a bash string; the README says it is "useful for building your project")
  3. `google-github-actions/auth@v2` with a JSON service-account key
  4. `setup-gcloud@v2`
  5. `gsutil -m rsync`
  6. `after_run`
- It has no `actions/setup-node` step and no dependency cache. A build would run on whatever Node version the runner image ships with.
- The job permissions are `contents: read`.

## 3. How files reach GCP

- Upload step, verbatim: `gsutil -m rsync -r ${{ inputs.dist_directory }} gs://${{ secrets.bucket_name }}`
  - **No `-d`.** Files you delete or rename locally stay in the bucket forever. Old URLs keep resolving, and hashed bundle files pile up.
  - **No `-h` / `setmeta`.** No `Cache-Control` or other metadata is set, so GCS defaults apply (see §4).
  - **No `-z` / `-j`.** Nothing is stored gzip-encoded.
  - `gsutil` infers Content-Type from the file extension. `.svg` correctly served as `image/svg+xml`. *Unverified:* less common extensions (`.wasm`, `.mjs`, `.webmanifest`) depend on gsutil's mimetype table and should be checked on staging.
- The buckets are publicly readable GCS buckets (observed via `x-goog-*` response headers and the XML error format).
- Workflow secrets: `GCP_PROJECT_ID`, `GCP_SERVICE_ACCOUNT_KEY`, `PRODUCTION_GCP_BUCKET`, `STAGING_GCP_BUCKET`. Auth uses a long-lived JSON key, not Workload Identity Federation.
- **Serving path:**
  - DNS for both `codymikol.com` and `staging.codymikol.com` → `35.194.26.146`.
  - Responses carry `server: Caddy` *and* `server: UploadServer` plus `x-goog-*` headers, so Caddy is reverse-proxying to GCS.
  - The VM is a single small instance in one zone; it isn't a GCP load balancer.
  - **Caddy's config (the Caddyfile) is not in any public codymikol repo** (code search for `reverse_proxy` / `storage.googleapis.com` returned nothing). Caddy also handles TLS and the HTTP→HTTPS `308` redirect.
  - **No Cloud CDN.** Every request goes through one small VM in one zone.

## 4. Headers and caching (observed)

| Header | Value |
|---|---|
| `cache-control` | `public, max-age=3600` on HTML and assets alike. This is GCS's default for publicly readable objects, since nothing sets it. |
| `content-encoding` | none, even with `Accept-Encoding: gzip, br`. `index.html` goes out as 19,922 bytes uncompressed. |
| `etag` | the GCS md5 |
| security headers (CSP, HSTS, …) | none observed |

Consequences:
- A deploy can take **up to 1 hour** to reach repeat visitors.
- Content-hashed assets can't get `immutable` / long max-age without pipeline changes.
- Text assets ship uncompressed unless the build pre-compresses them *and* the upload sets `Content-Encoding`. With the current workflow that would need `-z`/`-j` or `setmeta`, i.e. a gcp-deploy change.

## 5. Routing, 404 and SPA fallback (observed)

| Request | Result |
|---|---|
| `/` | 200 `index.html` |
| `/index.html` | 200 |
| `/does-not-exist-xyz` | **404 `application/xml`** with the body `<Error><Code>NoSuchKey</Code>…` |
| `/assets/` | 404 |
| `/404.html` | 404 (the file doesn't exist) |

- The XML error body shows Caddy proxies to the GCS **XML/JSON API endpoint**, not the bucket **website endpoint**. Any bucket website settings (main page suffix, not-found page) therefore **don't take effect** for missing paths. Even if `404.html` is added, it won't be served on a miss unless the Caddy config changes. That last point is an inference from the observed behaviour, since the Caddyfile isn't available.
- **No SPA fallback.** A deep link like `/work/foo` that isn't a real object returns the XML 404.
- *Unknown (needs the Caddyfile):*
  - whether `/sub/` resolves to `/sub/index.html` (there's no subdirectory index to test against today)
  - whether extensionless "clean URLs" (`/about` → `about.html`) work
  - how `/` gets mapped to `index.html`
- Safe assumption until checked: **only exact object keys plus the root `/` work.**

## 6. Prod vs staging

| | Staging | Production |
|---|---|---|
| Trigger | push to `main` | push to `production` |
| Bucket secret | `STAGING_GCP_BUCKET` | `PRODUCTION_GCP_BUCKET` |
| Everything else | identical | identical |

- Same reusable workflow at `@v1`, same `./public`, same project and service-account key.
- Promoting to prod means fast-forwarding `production` to `main`. Today both point at `2e47327`.
- Both hostnames sit behind the same Caddy VM.

## 7. What adding a build step (SSG / bundler) would take

Minimum, changing only this repo:
1. Add the toolchain (`package.json` + lockfile, etc.) on `main`.
2. In **both** workflow files add `before_run: 'npm ci && npm run build'` (or similar), and set `dist_directory` to the build's output directory (`./dist`). The other option is to build into `./public` and keep `public/` for sources-only static files, since many SSGs treat it that way.
3. Accept the defaults: an unpinned runner Node version, no dependency cache, 1-hour cache on everything, no compression, and stale files left in the bucket.

Probably wanted, and needing a `codymikol/gcp-deploy` change plus a new `v1.x` release:
- `actions/setup-node` with a pinned version and a cache, or a `node_version` input.
- `rsync -d` (or an input for it) to prune stale and hashed files. Note that `-d` makes the deploy authoritative for the whole bucket.
- Per-path `Cache-Control`: long + `immutable` for hashed assets, short / `no-cache` for HTML. A `setmeta` in `after_run` could do this, but it needs the bucket name, which is passed as a secret. Changing the reusable workflow is cleaner.
- Compression: `gsutil rsync -j html,css,js,svg,json`.

Needing the Caddy VM (outside IaC):
- a custom 404 page, SPA fallback (`try_files … /index.html`), clean URLs, compression, and security headers. All of these are Caddy config changes on the VM.
- An alternative is to point Caddy at the bucket website endpoint so a bucket-level not-found page and main page suffix take effect.

## Constraints that rule things out (as deployed today)

- **No history-API SPA routing.** Deep links 404 with an XML error. A single-page app must use only `/`, or use hash routing, unless the Caddyfile changes.
- **No custom 404 page.** Visitors see raw GCS XML.
- **Don't rely on directory-index or clean URLs** until the Caddyfile is checked. Link to explicit `.html` files, or verify on staging first.
- **No server-side anything.** It's pure object storage. Consistent with the "static only" preference.
- **Cache busting is weak.** Changes to HTML and un-hashed assets can be up to 1 hour stale for repeat visitors.
- **Performance budget has to assume no CDN and no compression.** A single small VM serves the bytes, so heavy interactive payloads cost more than they would on typical static hosts.
- **A build step is not ruled out.** Any toolchain that runs on `ubuntu-latest` from a bash command and emits a static directory works.
