# openshell-sandbox-catalog

Team-shared, reviewed distribution unit of OpenShell sandbox environments for `ods`
(the OpenShell dev-setup tool in `openshell-dev-setup`).

`ods.lock.yaml` is a schema-v3 catalog manifest. Every `sandbox_templates[]` entry is a
complete, independent environment definition: base image (by index and platform digests),
VM resources, OpenShell CLI version, base policy, guest adapter, guest files, host
substitutions, egress policy, and providers. There is no shared base, no template
inheritance, and no catalog-root environment content — an unrelated template edit can
never change another template's digest.

Templates may reference common files from this repository via strict `repo://` paths
(regular files only, hash-pinned). There is intentionally nothing else shared.

## Repository layout

```text
ods.lock.yaml     # schema-v3 catalog manifest; the unit of review and digest pinning
policies/         # base + environment egress policies and network-snippets
providers/        # credential-injection profile templates
guest/            # userland configuration uploaded into /sandbox
images/           # base image Dockerfile(s) built by CI here, referenced by digest
docs/             # Runbooks and gotchas (moved from openshell-dev-setup)
.github/workflows/base-image.yml   # multi-arch (arm64/amd64) build -> ghcr.io
```

## Installing and using a template

Schema-v3 support is implemented in `openshell-dev-setup` (the catalog migration branch); `ods catalog validate .` passes on this tree:

```zsh
ods catalog install <git-url> --git-ref <tag-or-commit> --alias <alias>
ods sandbox create --catalog <alias> --template tier1 --name <name>
```

Restore and reconcile pin to the exact selected template digest recorded at
create time. A template edit changes that digest; restore of an older backup to a
*different* template revision is rejected — the catalog revision used at create time
must be installed to verify or restore a sandbox created from it.

## Editing rules

- One template per environment. Copy a template to change it; never share roots.
- Every change to files referenced by the manifest must update the matching
  `hash` / `semantic_hash` / `profile_hash` in the same commit.
- Template names and provider IDs are unique within a template.
- Image and policy changes are digest-pinned; `latest` tags are never acceptable.
- Verify before committing: `ods catalog validate .` checks the whole tree
  against the manifest -- every `hash`, `profile_hash`, and `semantic_hash`.
  Run it before every commit; CI for the catalog does not exist yet.

## Status

Not yet released. No tag exists; do not depend on this repository from automation
until an immutable tag is published. Every raw-`hash`-pinned file in
`ods.lock.yaml` verifies against SHA-256. The `tier1` template content was
carried over from the previously reviewed environment; the only change to a
pinned file after extraction is a one-line comment in `guest/dotfiles/.bashrc`,
with the manifest hash updated in the same commit.

The base image is built by `.github/workflows/base-image.yml` on every push to
`main` that changes `images/base/**` and published to
`ghcr.io/bbrowning/openshell-dev-base` (`latest` tracks `main`, immutable
`sha-<short>` tags per build). The catalog references it by digest; the image
did not move registries or change names in the transfer out of
`openshell-dev-setup`.

Runbooks and gotchas moved here from `openshell-dev-setup`: `docs/tier1.md`,
`docs/lifecycle.md`, and `docs/gotchas.md`. References to the `ods` tool and gateway-setup docs point
at that repository, which keeps them.
