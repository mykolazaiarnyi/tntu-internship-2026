# AGENTS.md

## Cursor Cloud specific instructions

### Current repository state

This repo is **documentation-only** right now. All content lives under `docs/`
(plus `README.md`). There is no application source code yet — per `README.md`,
implementation will live under `src/` (planned services: `Projects.Api`,
`Tasks.Api`, plus `*.Tests` projects) once development begins. Until then there
is nothing to build, lint, or run beyond the docs themselves.

### Toolchain

- **.NET 8 SDK** is preinstalled in the VM snapshot (`dotnet --version` → `8.0.x`,
  installed via `apt` package `dotnet-sdk-8.0`). This is the declared runtime for
  the project (see `docs/prerequisites/development-prerequisites.md`).
- **Azure CLI (`az`)** and the **Cosmos DB emulator** are **not** installed and
  are **not** required to build/test/run services locally. `az` is only needed
  for Azure provisioning/deployment (Week 3), and there is no GA Linux Cosmos DB
  emulator — local dev that needs Cosmos must point at a cloud account (see the
  prerequisites doc).

### Building / testing / running once `src/` exists

Standard .NET commands apply (no special wrappers): `dotnet restore`,
`dotnet build`, `dotnet test`, and `dotnet run --project src/<Service>`. The
docs describe the intended layout and config; see `README.md` ("Repository
structure") and `docs/prerequisites/development-prerequisites.md`
("Environment Variables" / "Verification Steps").

### Gotchas

- `dotnet run` uses the `applicationUrl` from a project's
  `Properties/launchSettings.json` and **ignores** the `ASPNETCORE_URLS`
  environment variable unless you pass `--no-launch-profile` (or edit
  launchSettings). When port-checking a service, read the actual "Now listening
  on: ..." line from the run output rather than assuming your requested port.
