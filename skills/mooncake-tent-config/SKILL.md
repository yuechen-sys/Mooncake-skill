---
name: mooncake-tent-config
description: Use when creating, reviewing, or troubleshooting Mooncake TENT transfer-engine JSON configuration, including transfer-engine.json, MC_TENT_CONF, metadata/rpc settings, TCP/RDMA/NVLink transport selection, RDMA NIC whitelist/blacklist, policy routing, metrics, failover, or rail topology.
---

# Mooncake TENT Configuration

## Overview

Generate small, valid Mooncake TENT JSON configs. Prefer defaults. For RDMA, derive a usable NIC set from static topology before emitting a whitelist. For NVLink, add policy only for same-machine CUDA-memory requirements.

## Source Of Truth

Check current repository details when precision matters:

- Example full config: `mooncake-transfer-engine/tent/config/transfer-engine.json`
- Config/env loading: `mooncake-transfer-engine/tent/include/tent/common/config.h`, `mooncake-transfer-engine/tent/src/common/config.cpp`
- Runtime setup: `mooncake-transfer-engine/tent/src/runtime/transfer_engine_impl.cpp`
- Transport loading: `mooncake-transfer-engine/tent/src/runtime/transport_loader.cpp`
- NVLink defaults: `mooncake-transfer-engine/tent/src/transport/nvlink/nvlink_transport.cpp`, `mooncake-transfer-engine/tent/src/transport/mnnvl/mnnvl_transport.cpp`
- Policy details: `docs/source/design/tent/transport-selector.md`
- Metrics details: `docs/source/design/tent/metrics.md`
- Failover details: `docs/source/design/tent/failover.md`
- Rail topology example: `mooncake-transfer-engine/tent/config/cluster-topology.json`

## Default Rules

- Do not emit the full example config unless explicitly asked for a complete template.
- Do not configure metadata, RPC binding, RDMA tuning knobs, metrics, failover, rail topology, or policy unless requested or justified by a concrete failure.
- Do not include NVLink in the cross-host RDMA happy path. NVLink is same-machine CUDA-memory routing.
- Do not guess the best RDMA NIC from names such as `mlx5_0`. Derive it from RDMA-to-netdev mapping, link state, IP presence, default-route netdev, link speed, NUMA locality, and GPU topology.
- Generate strict JSON: no comments, no trailing commas, booleans as booleans, numbers as numbers.

## Workflow

1. Identify the path: TCP-only, RDMA, same-machine NVLink, hybrid NVLink+RDMA, RDMA with TCP fallback, policy routing, metrics, failover, or rail topology.
2. For TCP-only, emit the minimal TCP config from [recipes.md](references/recipes.md).
3. For RDMA, run the NIC discovery workflow in [rdma-discovery.md](references/rdma-discovery.md) before choosing `rdma_whitelist`.
4. Start with minimal output: `topology.rdma_whitelist`, `topology.rdma_blacklist`, `transports.rdma.enable`, and `transports.tcp.enable`.
5. For NVLink, verify the request is same-machine and CUDA-memory oriented before adding `transports.nvlink` or NVLink policy.
6. Add advanced fields only when the user provides a requirement or an observed error justifies it. Use [recipes.md](references/recipes.md) for policy, metrics, metadata, RPC, and rail topology patterns.
7. Validate file output with `python -m json.tool <file>`.
8. Mention relevant environment overrides only if they may affect the result. `MC_TENT_CONF` may be a file path or inline JSON string.

## Review Checklist

- JSON parses.
- Metadata and RPC fields are omitted unless requested.
- TCP-only config disables RDMA.
- RDMA config starts minimal and uses a discovered whitelist when topology information is available.
- RDMA whitelist is derived from common active RDMA devices, IP presence, default route, link speed, NUMA locality, and GPU topology.
- Device names match `ibv_devices`/`ibdev2netdev`.
- Policy transport names are enabled under `transports`.
- NVLink policies are limited to `same_machine: true`; remote CUDA traffic uses RDMA/TCP, not NVLink.
- MNNVL is only discussed or configured for explicit MNNVL/fabric-memory requirements.
- Environment variables are not silently overriding the JSON.
