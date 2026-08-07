# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A Terraform provider (Go, HashiCorp `terraform-plugin-sdk/v2`) for Proxmox VE. It exposes
`proxmox_vm_qemu`, `proxmox_lxc`, `proxmox_lxc_disk`, `proxmox_lxc_guest`, `proxmox_pool`,
`proxmox_cloud_init_disk`, `proxmox_storage_iso` resources and a `proxmox_ha_groups` data source
(see `proxmox/provider.go`). Almost all actual Proxmox API interaction is delegated to the
external module `github.com/Telmate/proxmox-api-go` (imported as `pveSDK`) — this repo is
primarily the adapter layer between Terraform's schema/state model and that SDK.

## Commands

```bash
go build -v ./...                 # compile check (what CI's "build" job runs)
gofmt -d $(find . -name '*.go')   # what `make fmt` checks (fails CI if it prints anything)
go vet ./...                      # what `make vet` / CI's "vet" job runs
staticcheck ./...                 # CI's "staticcheck" job (go install honnef.co/go/tools/cmd/staticcheck@latest)

go test -v ./...                  # unit tests (make test) — safe, no live server needed
go test -race -vet=off ./...      # what CI's "test" job runs

go test ./proxmox -run TestName -v   # run a single unit test
```

Acceptance tests (`resource.Test(...)` in `*_test.go`) are gated by `TF_ACC` and are skipped by
plain `go test`. They talk to a **real Proxmox VE server** — do not run them unless you have one
configured and intend to create/destroy resources on it:

```bash
export PM_API_URL=... PM_USER=... PM_PASS=...   # required, see testAccPreCheck in provider_test.go
make acctest TESTARGS='-run=TestAccProxmoxVmQemu_DiskSlot'
```

`make build` produces `bin/terraform-provider-proxmox`. `make local-dev-install` builds and copies
it into `~/.terraform.d/plugins/localhost/telmate/proxmox/...` for local `terraform init` testing
(see `docs/guides/developer.md` for wiring a `required_providers` block to that local path, and for
the `replace` directive trick used to point `go.mod` at a local checkout of `proxmox-api-go`).

## Architecture

- `main.go` just calls `plugin.Serve` with `proxmox.Provider()`.
- `proxmox/provider.go` defines the provider schema (`pm_*` fields), builds the `pveSDK.Client`
  (`getClient`), and does a startup permission check against the authenticated user/token unless
  `pm_minimum_permission_check` is disabled. `providerConfiguration` (holding the SDK client, a
  mutex/cond for `pm_parallel` throttling, and logging config) is the `meta` value every
  resource's CRUD funcs receive. `pmParallelBegin`/`pmApiLockHolder` implement the parallelism gate.
- `resource_vm_qemu.go` and `resource_lxc.go` are the two large resources (~1400 and ~1150 lines).
  Both are thin: they assemble their Terraform `Schema` map and CRUD functions almost entirely out
  of small field packages under `proxmox/Internal/resource/guest/...`, rather than defining schema
  or conversion logic inline.

### The field-package convention (`proxmox/Internal/resource/guest/**`)

Each Terraform-schema "field" (dns, tags, cpu, disk, network, pool, cloudinit, powerstate, ...)
lives in its own package with a consistent file split:

- `schema.go` — the `*schema.Schema` fragment for that field, plus a `Root` constant naming the
  top-level key. Resources compose these into their `Schema` map, e.g. `dns.Root: dns.Schema()`.
- `sdk.go` — converts `*schema.ResourceData` into the corresponding `pveSDK` config struct
  (`func SDK(d *schema.ResourceData) *pveSDK.GuestDNS`).
- `terraform.go` — the inverse: writes a `pveSDK` struct back into `ResourceData` via `d.Set`.
- Some packages add `helper.go` (+ `helper_test.go`) for pure logic that's unit-testable without a
  `ResourceData`/SDK struct in play — prefer putting new non-trivial logic here so it's testable.
- `*_legacy.go` variants (schema/sdk/terraform) exist where an older schema shape is still
  supported for backward compatibility alongside a newer one (e.g. `powerstate`, `startupshutdown`,
  `startatnodeboot`, `qemu/cpu`).
- `_sub` directories (e.g. `guest/_sub/mac`, `guest/lxc/_sub/acl`) hold sub-components nested
  inside a parent field's schema rather than field packages used directly by a resource.

`qemu/*` and `lxc/*` subtrees hold resource-specific fields (qemu disks/network/pci/usb/tpm/rng/...,
lxc mounts/networks/features/...); packages directly under `guest/` (name, node, pool, tags, dns,
sshkeys, reboot, description, vmid/guestid, powerstate, ...) are shared between qemu and lxc.

When changing how a field is read/written, find its package under `Internal/resource/guest` first —
don't add ad hoc conversion code directly in `resource_vm_qemu.go`/`resource_lxc.go`.

Other `Internal/` packages are small shared utilities: `util` (generics like `Pointer[T]`),
`validate`/`validator` (schema `ValidateFunc`/`ValidateDiagFunc` helpers), `parse`, `errormsg`,
`helper/size`, `pve/dns/nameservers`.

### Where the API logic actually lives

Most Proxmox-API-facing behavior (what fields exist, how they're validated/encoded for the PVE
API, retries, etc.) is in the separate `Telmate/proxmox-api-go` module, pinned in `go.mod`/`go.sum`
by pseudo-version (`vX.Y.Z-date-commit`). If a bug looks like it's in the SDK's behavior rather than
in this repo's schema/state adaptation, it likely needs a change (and a version bump) in that
module, not here.

## Testing conventions

- Unit tests are colocated (`foo.go` / `foo_test.go`), table-driven, and use
  `github.com/stretchr/testify` (`require`/`assert`) for assertions — see
  `proxmox/heper_qemu_test.go` or `proxmox/Internal/resource/guest/tags/helper_test.go` for the
  established style.
- Acceptance tests live in `*_test.go` next to the resource they cover (e.g.
  `resource_vm_qemu_test.go`) and use `resource.Test(t, resource.TestCase{...})` from
  `terraform-plugin-sdk/v2/helper/resource`, with HCL config built via `fmt.Sprintf` helper funcs.
  They require `TF_ACC=1` plus a reachable Proxmox VE server and target a hardcoded node name
  (`testAccProxmoxTargetNode` in `provider_test.go`) — treat these as integration tests against
  live infrastructure, not something to run casually or in a sandbox.
