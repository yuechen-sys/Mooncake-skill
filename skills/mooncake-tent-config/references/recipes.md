# TENT Config Recipes

## TCP Only

Use when the user wants TCP or wants to avoid RDMA:

```json
{
  "transports": {
    "tcp": {
      "enable": true
    },
    "rdma": {
      "enable": false
    }
  }
}
```

## Generic RDMA Without Host Access

Use only when host access is unavailable and the user still wants a generic RDMA config:

```json
{
  "transports": {
    "rdma": {
      "enable": true
    },
    "tcp": {
      "enable": false
    }
  }
}
```

Tell the user this may use management or slower links. When possible, ask for `ibdev2netdev`, `ip route`, and netdev speed output.

## RDMA With Discovered NIC Whitelist

```json
{
  "topology": {
    "rdma_whitelist": ["mlx5_1", "mlx5_2"],
    "rdma_blacklist": ["mlx5_0"]
  },
  "transports": {
    "rdma": {
      "enable": true
    },
    "tcp": {
      "enable": false
    }
  }
}
```

Replace device names with the devices selected by discovery. Keep this JSON minimal unless the user asks for policy, metadata, metrics, failover, or tuning.

## Same-Machine CUDA NVLink

Use for local GPU-to-GPU, CPU-to-GPU, or GPU-to-CPU transfer on the same machine through NVLink/CUDA. Do not use NVLink for remote cross-host traffic.

```json
{
  "transports": {
    "nvlink": {
      "enable": true
    }
  },
  "policy": [
    {
      "name": "same_host_cuda_nvlink",
      "segment_type": "memory",
      "same_machine": true,
      "local_memory": "cuda",
      "remote_memory": "cuda",
      "transports": ["nvlink"]
    }
  ]
}
```

## Hybrid Local NVLink And Remote RDMA

```json
{
  "topology": {
    "rdma_whitelist": ["mlx5_1", "mlx5_2"],
    "rdma_blacklist": ["mlx5_0"]
  },
  "transports": {
    "nvlink": {
      "enable": true
    },
    "rdma": {
      "enable": true
    },
    "tcp": {
      "enable": false
    }
  },
  "policy": [
    {
      "name": "same_host_cuda_nvlink",
      "segment_type": "memory",
      "same_machine": true,
      "local_memory": "cuda",
      "remote_memory": "cuda",
      "transports": ["nvlink"]
    },
    {
      "name": "remote_cuda_rdma",
      "segment_type": "memory",
      "same_machine": false,
      "local_memory": "cuda",
      "remote_memory": "cuda",
      "devices": ["mlx5_1", "mlx5_2"],
      "transports": ["rdma"]
    }
  ]
}
```

For MNNVL/fabric-memory requirements, mention that `MC_ENABLE_MNNVL` switches the CUDA loader to MNNVL; do not add MNNVL config unless asked.

## TCP Fallback

```json
{
  "topology": {
    "rdma_whitelist": ["mlx5_1", "mlx5_2"],
    "rdma_blacklist": ["mlx5_0"]
  },
  "transports": {
    "rdma": {
      "enable": true
    },
    "tcp": {
      "enable": true
    }
  },
  "policy": [
    {
      "name": "memory_rdma_tcp",
      "segment_type": "memory",
      "transports": ["rdma", "tcp"]
    }
  ]
}
```

If the user only asks to keep TCP available, enabling `tcp` is enough. Add `policy` only when fallback order must be explicit.

## NUMA-Local RDMA

```json
{
  "topology": {
    "rdma_whitelist": ["mlx5_1", "mlx5_2"],
    "rdma_blacklist": ["mlx5_0", "mlx5_3", "mlx5_4"]
  },
  "transports": {
    "rdma": {
      "enable": true
    },
    "tcp": {
      "enable": false
    }
  }
}
```

Select NICs from the discovered NUMA-local set. Do not add `policy` unless the user needs multiple routing rules in one config.

## Size-Based Routing

```json
{
  "policy": [
    {
      "name": "small_memory",
      "segment_type": "memory",
      "max_size": 1048576,
      "devices": ["mlx5_1", "mlx5_2"],
      "transports": ["rdma", "tcp"]
    },
    {
      "name": "large_memory",
      "segment_type": "memory",
      "min_size": 1048577,
      "devices": ["mlx5_1", "mlx5_2", "mlx5_3", "mlx5_4"],
      "transports": ["rdma", "tcp"]
    }
  ]
}
```

Merge this `policy` into the minimal RDMA+TCP config. Do not include size rules for ordinary RDMA configs.

## QoS Policy

Policy matching only takes effect when the application sets `Request.priority`. `tebench` can verify config loading and basic transfer behavior, but not HIGH/MEDIUM/LOW scheduling semantics.

```json
{
  "policy": [
    {
      "name": "high_priority_gpu_remote",
      "segment_type": "memory",
      "same_machine": false,
      "priority": "high",
      "local_memory": "cuda",
      "remote_memory": "cuda",
      "devices": ["<selected_rdma_0>", "<selected_rdma_1>"],
      "transports": ["rdma", "tcp"]
    }
  ]
}
```

Useful policy fields: `segment_type`, `transports`, `devices`, `priority`, `same_machine`, `local_memory`, `remote_memory`, `min_size`, and `max_size`.

## Metrics And Failover

Only include these when requested:

```json
{
  "metrics": {
    "enabled": true,
    "http_port": 9100
  },
  "max_failover_attempts": 3,
  "enable_auto_failover_on_poll": true
}
```

Metrics also require a build with `-DTENT_METRICS_ENABLED=ON`.

## Metadata

Keep metadata out of generated configs unless the user asks for it. TENT defaults to `p2p`.

```json
{
  "metadata_type": "etcd",
  "metadata_servers": "127.0.0.1:2379"
}
```

Supported `metadata_type` values include `p2p`, `etcd`, `redis`, and `http`. Redis credentials come from `MC_REDIS_USERNAME` and `MC_REDIS_PASSWORD`; `redis_db_index` must be `0` to `255`.

## RPC Binding

Leave RPC fields unset by default. For multi-node use, `rpc_server_hostname` must be reachable by peers and should not be `127.0.0.1`.

```json
{
  "rpc_server_hostname": "192.168.1.10",
  "rpc_server_port": 15000
}
```

## RDMA Environment Overrides

Warn about these only when debugging surprising RDMA behavior:

- `MC_IB_PORT` -> `transports/rdma/device/port`
- `MC_GID_INDEX` or `NCCL_IB_GID_INDEX` -> `transports/rdma/device/gid_index`
- `MC_MTU` -> `transports/rdma/endpoint/path_mtu`
- `MC_MAX_SGE` -> `transports/rdma/endpoint/max_sge`
- `MC_MAX_WR` -> `transports/rdma/endpoint/max_qp_wr`
- `MC_MAX_INLINE` -> `transports/rdma/endpoint/max_inline_bytes`
- `MC_SLICE_SIZE` -> `transports/rdma/workers/block_size`
- `MC_RETRY_CNT` -> `transports/rdma/workers/max_retry_count`
- `MC_DISABLE_GPU_DIRECT_RDMA` -> `transports/rdma/disable_gpu_direct_rdma`

## Rail Topology

Only create rail topology JSON when the user asks for multi-rail path preferences or provides measured bandwidth/latency.

```json
[
  {
    "src_host": "host-a",
    "dst_host": "host-b",
    "endpoints": [
      {
        "src_dev": "mlx5_1",
        "dst_dev": "mlx5_1",
        "src_numa": 0,
        "dst_numa": 0,
        "bandwidth": 20000.0,
        "latency": 8.5
      }
    ]
  }
]
```

Reference it from the main config only when needed:

```json
{
  "transports": {
    "rdma": {
      "workers": {
        "rail_topo_path": "/path/to/rail_topo.json"
      }
    }
  }
}
```
