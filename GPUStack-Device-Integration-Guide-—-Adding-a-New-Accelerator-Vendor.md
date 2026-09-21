How to add support for a new GPU/NPU vendor across the three GPUStack repos. All paths are repo-relative.

## The three repos and their roles

- `gpustack/runtime` — Python library/CLI (`gpustack-runtime`): detects accelerator hardware on a host and deploys GPU workloads (Docker/Kubernetes/Podman). Where applicable it can generate the CDI spec configuration a vendor requires — not all vendors support this.
- `gpustack/gpustack-operator` — Go Kubernetes operator: per-node device detection/management (Device Manager DaemonSet), device plugins, slicing, and the NFD → Kueue scheduling chain.
- `gpustack/runner` — per-backend inference runner Docker images (`pack/<backend>/`) plus the `gpustack-runner` Python catalog that lists them.

**Cross-repo alignment (the rule that ties everything together):**

- The vendor's **manufacturer string** must match between `runtime` (`ManufacturerEnum`, `gpustack_runtime/detector/__types__.py`) and the operator (`Manufacturer*` constants, `pkg/nodefeature/knowns.go`).
- The vendor's **backend name** in `runtime` (`_MANUFACTURER_BACKEND_MAPPING`) must match the `runner` backend name used in image tags (`{backend}{ver}-{service}{ver}`), so GPUStack can pick a runner image for a detected device.
- The **K8s resource name** (e.g. `nvidia.com/gpu`) must match between the operator's `_ManufacturerAcceleratableResourceNameMap` and runtime's resource-key env maps.

Suggested implementation order: `runtime` (detection) → `gpustack-operator` (K8s scheduling) → `runner` (inference images).

---

## 1. gpustack/runtime

### Modules to change

- New detector: `gpustack_runtime/detector/<vendor>.py` — implement the abstract `Detector` in `gpustack_runtime/detector/__types__.py`:
  - `is_supported()` — static; gate on `GPUSTACK_RUNTIME_DETECT`, then PCI presence (`get_pci_devices(vendor="0xXXXX")` from `detector/__utils__.py`), then try binding init.
  - `detect_info()` / `detect_usage()` — inventory and metrics, joined by UUID via `merge_devices_usage()`.
  - `get_topology()` — optional override.
- New vendored ctypes binding: `gpustack_runtime/detector/py<vendor>/__init__.py` — `CDLL` the vendor `.so` from a candidate-path list (template: `pydcmi/`, `pyixml/`).
- Optional CDI generator: `gpustack_runtime/deployer/cdi/<vendor>.py` — implement `Generator` in `deployer/cdi/__types__.py` (smallest example: `iluvatar.py`, ~138 lines). Only for vendors whose devices are injected via CDI specs — not all vendors support this; NVIDIA/Cambricon/Moore Threads rely on the vendor's own container toolkit instead.
- `gpustack_runtime/envs.py` — add entries to the per-backend resource-key maps (`GPUSTACK_RUNTIME_DETECT_BACKEND_MAP_RESOURCE_KEY`, `GPUSTACK_RUNTIME_DEPLOY_RESOURCE_KEY_MAP_*`).
- `pack/Dockerfile` — **the new device must be declared here**: add a `## Active all <Vendor> devices detection` comment block that spells out the `docker run` commands for privileged mode and non-privileged mode (covering both "vendor container runtime installed" and "not installed" cases), plus the vendor `ENV` block (`<VENDOR>_VISIBLE_DEVICES`, `LD_LIBRARY_PATH`, `GPUSTACK_RUNTIME_DEPLOY_MIRRORED_DEPLOYMENT_IGNORE_VOLUMES`). Follow the existing AMD/Ascend/Iluvatar blocks.
- `ruff.toml` — add `per-file-ignores` for the vendored `py<vendor>` binding (`["ALL"]`).

### Registration (all manual, no plugin system)

1. `detector/__types__.py` — add a `ManufacturerEnum` member + an entry in `_MANUFACTURER_BACKEND_MAPPING`.
2. `detector/__init__.py` — import and append to `_DETECTORS` (the single vendor registry).
3. `deployer/cdi/__init__.py` — import and append to `_GENERATORS` (only if the vendor needs CDI generation).
4. `envs.py` — the resource-key maps above + the `GPUSTACK_RUNTIME_DETECT` docstring option list.

### Testing

- `make test` (= `uv run pytest`).
- Add `tests/gpustack_runtime/detector/test_<vendor>.py` using the fake-binding pattern: a fake class mirroring the vendor API with a `calls` log, installed via `monkeypatch.setattr(<vendor>, "py<vendor>", fake)` + `GPUSTACK_RUNTIME_DETECT_NO_PCI_CHECK=True`; clear `lru_cache` in an autouse fixture. Template: `test_iluvatar.py`.
- Add a captured output fixture `tests/gpustack_runtime/detector/samples/detect_output_<vendor>_<model>.json` (from `gpustack-runtime detect --format json` on real hardware) — validated against the `Device` dataclass by `test_samples.py`.
- Binding load-path tests fake `ctypes.CDLL` and assert the `.so` search order (template: `test_pydmi.py`).

### CI workflows

- `.github/workflows/ci.yml` — lint (ruff/codespell/commitizen via pre-commit) + test matrix (linux/darwin × Python 3.10–3.12). Nothing vendor-specific to edit.
- `pack.yml` — builds the `gpustack/runtime` image from `pack/Dockerfile` (your vendor block ships in this image).
- `release.yml` — publishes to PyPI on `v*.*.*` tags.

### Examples to copy from

- **T-Head PPU, the canonical greenfield commit**: `git show b1a213e` ("feat: ppu detect") — touches exactly `detector/thead.py`, `detector/pyhgml/`, `detector/__init__.py`, `detector/__types__.py`, `envs.py`, `ruff.toml`, `deployer/cdi/thead.py`, `test_thead.py`, sample JSON, `README.md`.
- **Iluvatar** — cleanest mid-size detector + smallest CDI generator + the fake-binding test pattern.
- **Hygon** — reusing another vendor's binding stack (imports AMD's `pyamdgpu`/`pyhsa` + its own `pydmi` for MIG).

### Docs to update

- `README.md` — supported-device list.
- `envs.py` — `GPUSTACK_RUNTIME_DETECT` option list docstring.
- `tests/gpustack_runtime/detector/samples/README.md` — real-hardware capture table.
- `docs/` needs nothing (mkdocstrings autodoc picks up new modules automatically).

---

## 2. gpustack/runner

### Two-step onboarding

**Step 1 — register the vendor base image (mandatory, before any Dockerfile).**

- Open an issue in `gpustack/runner` registering the vendor's base image. The image must be publicly accessible; a time-limited availability window is acceptable.
- GPUStack then runs the copy workflow (`.github/workflows/copy.yml`) once to mirror it to DockerHub as `gpustack/runner:{backend}{ver}-...-vanilla`.
- Why this is mandatory: vendors have deleted their own base images in the past, breaking every downstream build. The runner pipeline therefore builds only from the mirrored `-vanilla` image — never from the vendor's upstream registry directly.

**Step 2 — submit per-engine Dockerfiles based on the `-vanilla` image.**

- The merged single-file `pack/<backend>/Dockerfile` is the **legacy** layout — do not use it for new integrations. Provide one file per inference engine, stating the concrete engine version it builds:
  - `pack/<backend>/Dockerfile.vllm` for vLLM, `pack/<backend>/Dockerfile.sglang` for SGLang. (The build prefers `Dockerfile.{service}` when present.)
  - `ARG {BACKEND}_VERSION=...` style naming; stages ending with `ENTRYPOINT [ "tini", "--" ]`.
  - Each file must end with the two marked sections:
    - `## Probe Dependencies` — exactly one `ARG DEPENDENCY_PACKAGES` immediately before the `RUN --mount=type=bind,from=shared,source=probe_dependencies.sh ...` call (enforced by tests; keep it the last build step).
    - `## Export Dependencies` — a final `FROM scratch AS {service}-deps` stage copying the probed `/etc/gpustack-runner/dependencies.json` out, so CI can extract it from the same buildx build.

### Other modules to change

- `pack/matrix.yaml` — add build rules: `backend`, `services`, optional `platforms` (default amd64+arm64), `args` (versions, base images).
- `pack/dependencies.json` — the feature guide: if an image gains a capability because of a Python dependency (e.g. `torch-npu`, `vllm-ascend`, `mooncake-transfer-engine-npu`), declare that dependency here. The build-time probe records it and `runner.py.json` then carries the corresponding entry, so any tool querying the runner catalog can perceive the capability.
- `gpustack_runner/runner.py` — add the backend to the `_RE_DOCKER_IMAGE` tag-parsing regex alternation.
- `gpustack_runner/cmds/images.py` — add the backend to `_AVAILABLE_BACKENDS` (CLI `--backend` choices). Keep this list and the regex in sync — they are the two places a backend name is hardcoded in Python.
- Workflow choice lists: `.github/workflows/pack.yml`, `discard.yml`, `prune.yml` (`workflow_dispatch` `backend` options).

### Registration

- There is no code-level registry. The catalog `gpustack_runner/runner.py.json` is **machine-maintained**: the `pack.yml` pipeline builds images and `pack/merge_runner.sh` merges results into the JSON via an automated PR. Do not hand-edit it.
- Recognition of an image as belonging to a backend is purely the `_RE_DOCKER_IMAGE` regex over the tag.

### Testing

- `make test` (= `uv run pytest`).
- `tests/pack/test_probe_wiring.py` — auto-extends from `matrix.yaml`: parses every (backend, service) pair, resolves its Dockerfile as CI does, and asserts the probe/export-section invariants. **A malformed new Dockerfile fails CI here without ever building an image.**
- `tests/pack/test_dependencies.py` — validates `dependencies.json`.
- `tests/gpustack_runner/fixtures/test_list_runners_by_backend.json` — regenerated automatically by `merge_runner.sh`.
- No hardware/inference tests in this repo. Validate Dockerfiles via the `dry_run` input of the `pack.yml` dispatch, or build locally with `make package`.

### CI workflows

- `ci.yml` — lint + test on PRs; deliberately does not ignore `pack/**` so the probe-wiring tests run.
- `pack.yml` — manual dispatch, the real image pipeline: expand matrix → buildx per platform → manifest merge → PR updating `runner.py.json`.
- `copy.yml` — the one-time mirror of the vendor's registered base image to DockerHub as `-vanilla` (step 1 above).
- `discard.yml` / `prune.yml` — catalog maintenance; `squash.yml` — layer squashing; `release.yml` — PyPI publish.

### Examples to copy from

- **Modern per-engine template**: `pack/hggc/Dockerfile.vllm` + `pack/hggc/Dockerfile.sglang` — repack a `-vanilla` base, with the `## Probe Dependencies` / `## Export Dependencies` sections. Onboarding changeset: `git show e411ebf` ("feat: support hggc").
- **Full-featured**: `pack/cann/` (chip variants via `CANN_ARCHS`, patches, vendored tarballs) and `pack/cuda/`.
- `pack/musa/Dockerfile` shows the legacy merged layout — reference only, do not copy.

### Gotchas

- Never reference the vendor's upstream base image in a Dockerfile — always the mirrored `-vanilla` one.
- Chip-variant vendors (like CANN 910b/a3/310p) need a variant-to-tag branch in `pack/expand_matrix.sh` (see the hardcoded `cann` special case) or the variant never reaches the tag/catalog.
- Backend/service names and tags must be lowercase.
- Builds must pass `--target {service}` and `--build-context shared=../shared`.
- Existing inconsistency to avoid copying: `cmds/images.py` lists `neuware` but the `runner.py` regex does not parse it.

### Docs to update

- `README.md` — the per-vendor supported-backend tables (and optionally the naming-convention example table). The "Integration Process → Ingesting a New Accelerated Backend" section is the existing how-to; extend it if your vendor breaks a convention.

---

## 3. gpustack/gpustack-operator

### Modules to change (end-to-end)

1. **CGO binding** for the vendor management library:
   - Create `gen/binding/<lib>/` with the vendor header(s) + `config.yaml` (c-for-go config; template: `gen/binding/hgml/config.yaml`).
   - Run `make generate binding` (or `make generate <lib>`) → emits `binding/<lib>/`.
   - If the vendor lib collides with NVML symbols or needs custom dlopen, follow the hand-written wrapper model of `binding/dcmi` / `binding/dmi` (see `docs/architecture/internals.md`).
2. **Detector**: new package `pkg/devicemanager/detector/<vendor>/` implementing `device.Detector` (`pkg/device/types.go`): `Name()`, `DetectAccelerator(noPciCheck)`, `MonitorAccelerator(noPciCheck)`; a `New(device.DetectorOptions) device.Detector` constructor; PCI gating via `binding.GetPCIDevices` + `nodefeature.GetPciVendorID`. Optional: `AcceleratorProcessDetector`, `AcceleratorPartitionDetector` (MIG-style). Minimal template: `detector/metax/device.go`.
3. **Allocator + device plugin**: new package `pkg/devicemanager/allocator/<vendor>/` implementing `device.Allocator`, embedding `deviceplugin.ResourceServer` with `GetContainerAllocateResponse` for vendor-specific device nodes/env/mounts/CDI (template: `allocator/metax/deviceplugin.go`), plus an exported `NewPreflighter(device.PreflighterOptions) device.AcceleratorPreflighter`.
4. **Identity data** in `pkg/nodefeature/knowns.go`: add the `Manufacturer<Vendor>` constant; entries in `_ManufacturerPciVendorIDMap` and `_ManufacturerAcceleratableResourceNameMap` (mandatory); `_ManufacturerAcceleratableRuntimeNameMap`, `_ManufacturerPartitionKindMap` (optional). All overridable via `GPUSTACK_<MANUFACTURER>_*` env vars.
5. **Chart**: add a `global.manufacturers` row in `deploy/gpustack-operator/chart/values.yaml` (pinned equal to nodefeature by a test — enforced, not optional) and vendor-specific hostPath mounts in `chart/templates/device-manager/daemonset.yaml`.
6. **Image**: per-vendor `ENV` block in `pack/gpustack-operator/Dockerfile` (visibility env vars, `LD_LIBRARY_PATH`).
7. **Optional — slicing shim**: `csrc/<vendor>/<name>-shim/` (own `build.sh` + `testing/`), a Dockerfile `xbuild-<vendor>-*` stage + `COPY --from`, an `ld.so.preload` under `pack/gpustack-operator/rootfs/etc/gpustack/lib/<vendor>/`, a build script in `pack/gpustack-operator/external/<vendor>/`, and possibly a `pack/<vendor>-devel/` base image (example: `pack/thead-ppu-devel/`).
8. **API types**: a plain vendor needs none. If you touch `api/`, run `make generate`; CI fails on a stale tree.

### Registration (three static registries, linux-gated)

- `pkg/devicemanager/detector/detector_linux.go` — `supportedDetectorCreators`.
- `pkg/devicemanager/allocator/allocator_linux.go` — `supportedAllocatorCreators`.
- `pkg/devicemanager/preflight/preflight_linux.go` — `supportedPreflighterCreators`.
- NFD labels need no per-vendor rule file: the chart renders one Device Manager DaemonSet per manufacturer, scheduled via the NFD `pci-<vendorID>.present` label; the device-manager publishes `acceleratable.feature.gpustack.ai/<manufacturer>*` labels automatically.
- Caveat: the chart row alone does nothing for an unknown manufacturer — the Go-side registries must exist first (detector option validation rejects unknown names).

### Testing

- `make test` (= `go test -race -cover -shuffle=on`, CGO on); `make test chart` for Helm chart tests.
- Colocated table-driven tests: `detector/<vendor>/*_test.go`, `allocator/<vendor>/*_test.go` — fake clients heavily used.
- **Chart-pinning tests that fail until you add the chart row**: `TestChartManufacturersMatchNodeFeature`, `TestChartRuntimeClassesFollowTheRuntimeInjectors` in `pkg/worker/kuberess/chart_test.go`.
- Optional product presets: `pkg/nodefeature/unit_resources_preset.yaml` is tied to `docs/reference/instance-type-unit-resources.md` by a docs test.
- csrc shims carry their own C test suites (`csrc/<vendor>/<shim>/testing`, `build.sh check`).
- E2E: `testing/infra` provisioners + sample device manifests under `testing/sample/devices/`.

### CI workflows

- `ci.yml` — build+test+image; touching `pack/gpustack-operator/Dockerfile`, `csrc/**`, or `go.sum` marks the build "heavy" and routes to bigger runners.
- `api.yml` — regenerate-and-diff check (only if `api/` touched). `chart.yml` — chart lint/test/publish. `docs.yml` — markdown/spec contracts. `base-image.yml` — `pack/` base images (e.g. `thead-ppu-devel`).
- Explicit-only validation skills (run them yourself when triggered): chart/image changes → `gpustack-operator-chart-e2e`; reconcile/webhook changes → `gpustack-operator-e2e`; `Dockerfile`/`csrc/`/`pack/thead-ppu-devel/`/`allocator/hygon` changes → `gpustack-operator-xbuild-and-verify`.
- Lint routing after your change: markdown → `make lint docs`; chart → `make lint chart`; everything else → `make lint`.

### Examples to copy from

- **Smallest complete vendor — metax**: `gen/binding/mxsml/` → `binding/mxsml/`; `detector/metax/`; `allocator/metax/`; three registries; chart row + daemonset mounts; Dockerfile ENV; docs rows.
- **Adding a new binding (incl. NVML-symbol-collision wrapper)**: `git show e2a67fc2` ("feat(devicemanager): schedule hygon dcu hardware partitions").
- **Slicing shim**: `git show 6c5926f0` (T-Head PPU) and `git show d1b729d8` (AMD ROCm); Iluvatar shows reusing NVIDIA's HAMi-core artifact instead of a new shim.
- For hardware partitioning: `nvidia` / `hygon` / `thead` allocators; docs pattern in `docs/operation/{nvidia,hygon,thead}-mig.md`.

### Docs to update

- `docs/vendor-prerequisites.md` — per-manufacturer section + "Who injects the devices" table.
- `docs/architecture/device-discovery.md` — manufacturer map table; logical-slicing section if applicable.
- `docs/architecture/internals.md` — per-manufacturer package list + CGO bindings list.
- `docs/settings.md` — the `GPUSTACK_<MANUFACTURER>_*` env vars.
- `docs/operation/<vendor>-mig.md` if the vendor has hardware partitioning (pattern: existing nvidia/hygon/thead pages).
- `docs/reference/instance-type-unit-resources.md` if adding product presets (enforced by a docs test).
- `docs/README.md` — index, if adding a page. Also touched by vendor mentions: `docs/accelerator-requests.md`, `docs/architecture/scheduling-chain.md`.

---

## Final checklist for a new vendor "XPU"

- [ ] runtime: `detector/xpu.py` + `pyxpu/` binding + registration in `__types__.py` / `detector/__init__.py` / `envs.py` (+ CDI generator only if the vendor supports CDI) + `pack/Dockerfile` vendor block with privileged/non-privileged `docker run` instructions + tests + sample JSON + README.
- [ ] operator: `gen/binding/<lib>` + `make generate` → `binding/<lib>`; `detector/xpu/` + `allocator/xpu/`; three `*_linux.go` registries; `knowns.go` maps; chart row + daemonset mounts; Dockerfile ENV; (shim if slicing); unit tests + chart tests green; docs pages.
- [ ] runner: base-image registration issue → `-vanilla` mirror via `copy.yml`; then `pack/xpu/Dockerfile.vllm` + `Dockerfile.sglang` (each with `## Probe Dependencies` / `## Export Dependencies` sections) + `matrix.yaml` + `dependencies.json` feature entries + `_RE_DOCKER_IMAGE` + `_AVAILABLE_BACKENDS` + three workflow choice lists + README tables; `make test` green; dry-run the pack workflow.
- [ ] alignment: same manufacturer string, same backend name, same K8s resource name in all three repos.
