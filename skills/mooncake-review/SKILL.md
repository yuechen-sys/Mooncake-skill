---
name: mooncake-review
description: Use when reviewing, building, testing, or debugging Mooncake Transfer Engine, Mooncake EP, or Mooncake PG changes, especially CUDA, RDMA, IBGDA, P2P, wheel packaging, tebench, qjh005/qjh006 validation, or EP/PG runtime tests.
---

# Mooncake Review

## Overview

Mooncake review must separate PR bugs from cluster, driver, RDMA, packaging, and test-environment failures. For Transfer Engine, EP, and PG changes, compiling is not enough: validate the packaging path and at least one representative runtime path.

## Required Flow

1. Create an isolated worktree for the PR. Prefer a shared home-directory path when tests will run on qjh005/qjh006; do not assume `/tmp` is shared.
2. Run `git submodule update --init --recursive` before building.
3. Inspect the PR diff and identify touched surfaces: TE core, device transports, EP, PG, build system, wheel packaging, examples, or tests.
4. Check the execution host before blaming the PR. For GPU/RDMA/IBGDA details, read [environment.md](references/environment.md).
5. Build the normal CUDA/EP path. For commands and packaging checks, read [build-and-wheel.md](references/build-and-wheel.md).
6. Run tests that match the touched surface. For EP/PG and tebench commands, read [validation.md](references/validation.md).
7. Report findings as code issues, build/package issues, environment blockers, verified commands, and residual risk.

## Review Hotspots

- CMake changes that require newer tools than the repository minimum or cluster default.
- Build artifacts hidden behind optional flags but required by wheel packaging.
- CUDA device id vs global rank confusion.
- IBGDA QP layout: host-side QP creation order must match device-side indexing.
- CUDA/MUSA macro guards around headers and source files.
- Failure paths that leave CUDA runtime errors uncleared.
- Destructors and cleanup paths that can throw during CUDA driver shutdown.
- Fallback paths after IBGDA, IPC, fabric memory, or RDMA failures.
- Linking changes that affect Go, Python extensions, examples, or non-CMake consumers.

## Reporting Rule

Do not report an EP failure as a PR bug until GPU visibility, NVIDIA DKMS, `nvidia_peermem`, RDMA devices, and IBGDA permissions are confirmed on the machine that ran the test. If the environment is not known-good, label the result as environment-unresolved and explain the evidence.
