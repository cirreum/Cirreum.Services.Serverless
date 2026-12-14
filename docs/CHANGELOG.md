# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.0.67] - 2026-12-14

### Updated

- Updated NuGet packages (.NET 10.0.16 security servicing wave).

## [1.0.66] - 2026-11-29

### Updated

- Updated NuGet packages (.NET 10.0.15 servicing wave).

## [1.0.65] - 2026-10-26

### Updated

- **`Cirreum.Domain`** — `5.1.0` → `5.1.1` (re-pinned against `Cirreum.Contracts` 6.2.0, host invocations). Where referenced, **`Cirreum.Messaging.Distributed`** — `2.0.6` → `2.1.0` (envelope `Subject`).

## [1.0.64] - 2026-10-25

### Updated

- Updated NuGet packages.

## [1.0.63] - 2026-08-29

### Updated

- Updated NuGet packages.

## [1.0.62] - 2026-08-25

### Updated

- Updated NuGet packages.

## [1.0.61] - 2026-08-24

### Updated

- Updated NuGet packages.

## [1.0.60] - 2026-08-20

### Updated

- Updated NuGet packages.

## [1.0.59] - 2026-08-19

### Updated

- Updated NuGet packages.

## [1.0.58] - 2026-08-17

### Updated

- Updated NuGet packages.

## [1.0.57] - 2026-08-04

### Updated

- Updated NuGet packages (Cirreum spine 4.2.0 wave: `Cirreum.Contracts` 4.2.0 / `Cirreum.Domain` 4.2.0 and current patch releases).

## [1.0.56] - 2026-07-31

### Updated

- Updated NuGet packages (Cirreum spine 4.0.1 wave: `Cirreum.Contracts` 4.0.1 / `Cirreum.Domain` 4.0.1 / `Cirreum.Kernel` 2.0.1 / `Cirreum.AuthenticationProvider` 2.0.3).

## [1.0.55] - 2026-07-30

### Updated

- Re-pinned `Cirreum.Domain` `2.0.0` → `3.0.0` — restores operation-authorization enforcement
  (the fail-open intercept fix shipped in Domain 2.0.1/3.0.0) and adopts the `IPolicyAuthorizer`
  vocabulary; see Cirreum.Domain `MIGRATION-v3.md`.

## [1.0.54] - 2026-07-27

### Updated

- Updated NuGet packages.

## [1.0.53] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.52] - 2026-07-24

### Updated

- Updated NuGet packages.

## [1.0.51] - 2026-07-20

### Fixed

- **`UserAccessor` now stamps the caller's `AuthenticationBoundary` during user-state
  assembly.** The serverless host never resolved an `IAuthenticationBoundaryResolver`,
  so every authenticated Functions caller carried the unresolved default
  (`AuthenticationBoundary.None`) and grant providers gating on `Global`/`Tenant`
  could never pass — the same seam restored for the server host under ADR-0032.
  `AddCoreServices()` now `TryAdd`-registers the Kernel default resolver
  (authenticated → `Global`; an app-registered resolver wins), and the accessor
  resolves it from the invocation's services with a `null` scheme (a Functions
  binding context carries no ASP.NET authentication scheme). A missing resolver
  still leaves the unresolved default rather than failing the invocation.
- Removed the dead `ServerlessUser.SetAnonymous` method (no callers) and the stale
  exception-message reference to it.
- **Anonymous user states are no longer a shared process-wide singleton.** The
  accessor cached one static mutable `ServerlessUser` and handed it to every
  anonymous invocation — a latent cross-invocation contamination hazard (any future
  mutation of the shared instance would leak everywhere). Each invocation now gets
  its own instance, cached per function context like the authenticated path, and the
  anonymous path also receives a resolved boundary stamp
  (`IsAuthenticationBoundaryResolved` is `true` with `None`) when a resolver is
  registered.
- First test suite (`tests/Cirreum.Services.Serverless.Tests.slnx`): anonymous
  fallbacks, per-invocation caching, and boundary stamping with and without a
  registered resolver.

### Updated

- Updated NuGet packages.

## [1.0.50] - 2026-07-19

### Updated

- Updated NuGet packages.

## [1.0.49] - 2026-07-07

### Removed

- Removed the internal `EmptyTransportPublisher` / `IDistributedTransportPublisher<>` registration from `AddCoreServices`. That transport-publisher seam was dissolved in `Cirreum.Messaging.Distributed 1.2.0` — the no-op type no longer exists, so the registration was a compile error once this package re-pinned to 1.2.0. No effect on serverless hosts: the registration resolved to a no-op that nothing consumed (outbound distribution now runs through the Conductor bridge).

### Updated

- Updated NuGet packages.

## [1.0.46] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.45] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.44] - 2026-07-04

### Updated

- Updated NuGet packages.

## [1.0.43] - 2026-05-10

### Updated

- Updated NuGet packages.

## [1.0.42] - 2026-05-07

### Updated

- Updated NuGet packages.

## [1.0.41] - 2026-05-01

### Updated

- Updated NuGet packages.
