# Waddle

This extension, Waddle, allows you to ... <extension_goal>.

It was made from [hugr-lab/extension-template](https://github.com/hugr-lab/extension-template), DuckDB's
[extension template](https://github.com/duckdb/extension-template) with publication into a
[kista](https://github.com/hugr-lab/duckdb-extension-repository) tenant's catalogue, whose channels
serve it. It builds with DuckDB's own `extension-ci-tools`, exactly as DuckDB's community repository
builds it.

## Building

```sh
git clone --recurse-submodules <this repository> && cd <it>
make            # or: GEN=ninja make release
```

The example links OpenSSL through vcpkg (`vcpkg.json`): set `VCPKG_TOOLCHAIN_PATH` as DuckDB's
[template guide](https://github.com/duckdb/extension-template/blob/main/docs/README.md) says, or remove
the dependency. The build writes:

```text
./build/release/duckdb                                       the shell
./build/release/test/unittest                                the test runner
./build/release/extension/waddle/waddle.duckdb_extension     the loadable extension
```

## Running and testing

```sh
./build/release/duckdb -unsigned -c "LOAD 'build/release/extension/waddle/waddle.duckdb_extension'; SELECT waddle('Jane');"
make test        # the SQL tests in test/sql
```

## CI and publishing

`.github/workflows/distribution.yml` builds every platform of DuckDB's matrix on each push and pull
request. On a `v*` tag it also publishes the builds into a kista tenant's catalogue, as the tenant's
own source (`tenant:<tenant>`), when the repository has the `KISTA_URL` variable; the tenant's
channels that follow the tenant's own source place them. Configuration is in the repository's
variables and secrets, never in the code:

| Name | Kind | What |
| --- | --- | --- |
| `KISTA_URL` | variable | the kista's public URL, e.g. `https://kista.example.org` |
| `KISTA_TENANT` | variable | the tenant whose catalogue the builds go into |
| `KISTA_VISIBILITY` | variable | `private` (the default) or `public` |
| `KISTA_ENVIRONMENT` | variable | the GitHub environment of the publish job, whose secret holds the key |
| `KISTA_PUBLISHER_KEY` | secret | the private half of one of the tenant's publisher keys, an SSH key: each request is signed with it |

**The publisher key** (kista specs 0023 and 0053). CI signs each request with one of the tenant's
publisher keys, an SSH key, as you sign in to GitHub with one; kista holds only the public half. A
key holds no grant: what it signs publishes as the tenant, into the tenant's own source. Once:

```sh
d=$(mktemp -d)    # the key stays out of the repository
ssh-keygen -t ed25519 -N '' -C waddle-ci -f "$d/publisher_key"

# kista's administrator (a tenant administrator, or the server's with the CLI): the key's public
# half on the tenant, and each channel that takes the tenant's builds, following the tenant's own
# source: a production channel in manual mode (an administrator places each version), a development
# or staging one in auto mode (each version placed at its arrival)
kista admin tenant publisher-key add <tenant> "$d/publisher_key.pub" -expires 365d
kista admin channel follow <tenant>/<channel> tenant:<tenant> -mode manual   # production
kista admin channel follow <tenant>/<channel> tenant:<tenant> -mode auto     # development, staging
# the channel serves the extension's DuckDB version, registered on the server first (by the
# server's administrator: kista admin version add v2.0.1 -kind release)
kista admin channel versions <tenant>/<channel> -add v2.0.1

# check the key: kista answers with the tenant's own source (tenant:<tenant>) and the key
# the fork's publication script, at the commit distribution.yml pins (docs/UPDATING.md)
curl -fsSLo "$d/kista_publish.py" \
  https://raw.githubusercontent.com/hugr-lab/extension-ci-tools/0f64905972c33881090a94af99e404e22fbaf65a/scripts/kista_publish.py
KISTA_PUBLISHER_KEY="$d/publisher_key" python3 "$d/kista_publish.py" \
  --url <kista URL> --tenant <tenant> --name waddle --check

# an environment only v* tags may deploy to, the key as its secret, and the variables
gh api -X PUT repos/<owner>/<repo>/environments/release --input - \
  <<< '{"deployment_branch_policy":{"protected_branches":false,"custom_branch_policies":true}}'
gh api -X POST repos/<owner>/<repo>/environments/release/deployment-branch-policies -f name='v*' -f type=tag
gh secret set KISTA_PUBLISHER_KEY --env release < "$d/publisher_key"
gh variable set KISTA_ENVIRONMENT --body release
gh variable set KISTA_URL --body <kista URL>
gh variable set KISTA_TENANT --body <tenant>
rm -r "$d"
```

Only a job of a `v*` tag may run in the `release` environment, so only it reads the key: a workflow
pushed on a branch cannot. Anyone who may push a `v*` tag, on any commit, still publishes: protect
`v*` tags with a ruleset, and add required reviewers to the environment. An environment without
such rules gives the key to any workflow of the repository. To replace the key, register the new
one, replace the secret, then remove the old one in kista (`kista admin tenant publisher-key
list|remove`).

**Every key of the tenant publishes every name of the tenant**, not only this extension, so how the
channels take the tenant's source is what keeps a stolen or mistaken key's build out of production:
a production channel follows `tenant:<tenant>` in `manual` mode, or with a delay long enough to
remove a stolen key (`kista admin channel hold`), and `auto` is for development or staging channels.
Builds that must not share a trust boundary (another team, another customer) belong in separate
tenants.

kista checks each build. Each channel that follows the tenant's own source places it (an `auto`
follow after the channel's delay, a `manual` one when an administrator places it) and signs it with
the channel's key: no signing key is needed in CI. The job summary says where each build was placed.
The job succeeds even when no channel places a build (`placed in no channel yet` in the job summary:
no channel follows the tenant's own source, a `manual` follow, the channel's delay, or a DuckDB
version the channel does not serve), so read the summary. wasm builds are skipped until kista takes
them. See kista's [Publishing](https://hugr-lab.github.io/duckdb-extension-repository/publishing/)
page.

The kista job also takes `entry_summary` and `icon` (a square PNG of the repository, 64 to 512 pixels
by default), which set the summary and icon of the tenant's catalogue entry (`tenant:<tenant>`)
after its builds; see the fork's
[KISTA.md](https://github.com/hugr-lab/extension-ci-tools/blob/main/KISTA.md).

To publish to DuckDB's community repository as well, submit the extension as the
[community extensions](https://github.com/duckdb/community-extensions) repository describes: it
builds this repository the same way. A kista channel that mirrors the community may then already
have a rule naming `upstream:community` for `waddle`, and a follow never takes over a name that has a
rule: a channel administrator gives the name to the tenant's own source with
`kista admin channel source <tenant>/<channel> waddle -set tenant:<tenant> -mode auto`
(`-mode manual` in a production channel).

## Installing from kista

DuckDB reads the channel's keys from its `.well-known` file through httpfs. A private release (the
default, `KISTA_VISIBILITY`) also needs a token that may install it, in an http secret scoped to the
channel; a public one does not:

```sql
SET allow_extension_repositories = 'allowed';
LOAD httpfs;
CREATE SECRET acme_token (TYPE http, BEARER_TOKEN '<token>',
  SCOPE 'https://kista.example.org/<tenant>/<channel>/');   -- private releases only
CREATE EXTENSION REPOSITORY acme WITH PREFIX 'https://kista.example.org/<tenant>/<channel>';
INSTALL waddle FROM acme;
LOAD waddle FROM acme;
```

See kista's [Using kista from DuckDB](https://hugr-lab.github.io/duckdb-extension-repository/duckdb/)
page, including how to get httpfs from kista itself.

## Updating DuckDB

DuckDB is the `duckdb` submodule's commit; see [docs/UPDATING.md](docs/UPDATING.md).

## Specs

`specs/` holds one short spec per feature (`specs/TEMPLATE.md`), written before the code.
