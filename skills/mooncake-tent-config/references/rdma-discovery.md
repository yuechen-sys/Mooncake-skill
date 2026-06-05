# TENT RDMA NIC Discovery

When the user asks for a default RDMA config and host access is available, discover a high-bandwidth usable NIC set before writing JSON. Do not write helper scripts for this; use standard shell commands directly.

Run on every peer host:

```bash
ibdev2netdev
ip -br -4 addr
ip route show default
for n in /sys/class/net/*; do dev=${n##*/}; printf "%s " "$dev"; cat "$n/speed" 2>/dev/null || true; done
for n in /sys/class/net/*; do dev=${n##*/}; printf "%s " "$dev"; cat "$n/device/numa_node" 2>/dev/null || true; done
nvidia-smi topo -m
```

Run `nvidia-smi topo -m` only when NVIDIA GPUs are present or the user asks for CUDA/NVLink/GPU-local RDMA behavior.

Selection rules:

- Keep only RDMA devices that exist and are `Up` on all peer hosts.
- Map each RDMA device to its netdev with `ibdev2netdev`.
- Keep devices whose mapped netdev has an IPv4 address on every peer.
- Prefer excluding the default-route netdev. It is often the management path, not the best RDMA data path.
- Read link speed from `/sys/class/net/<netdev>/speed` or `ethtool <netdev>`. Treat unknown, missing, or non-positive speed as lower confidence.
- Read NUMA node from `/sys/class/net/<netdev>/device/numa_node` when available.
- If workload locality is known, choose the highest aggregate-speed RDMA set within the relevant NUMA node or GPU/NPU locality.
- For CUDA workloads, use `nvidia-smi topo -m` to map GPUs to NICs. Prefer NICs marked `PIX`, then `NODE`, then `SYS`, subject to common availability and link speed.
- If all GPUs participate and each high-speed NIC is close to a different GPU subset, keep the aggregate GPU-local NIC set instead of overfitting to one NUMA node.
- If locality is unknown, choose the common non-management RDMA set with the largest aggregate link speed.
- Put non-selected common RDMA devices in `rdma_blacklist` so TENT does not accidentally use slower or management links.

Example interpretation:

```text
mlx5_0 -> eth0 Up, default route, speed 200000
mlx5_1 -> eth1 Up, speed 400000, NUMA 0
mlx5_2 -> eth2 Up, speed 400000, NUMA 0
mlx5_3 -> eth3 Up, speed 400000, NUMA 1
mlx5_4 -> eth4 Up, speed 400000, NUMA 1
```

If workload locality is unknown, the default RDMA set is `mlx5_1` through `mlx5_4`, with `mlx5_0` blacklisted. If the workload is NUMA 0 local, prefer `mlx5_1` and `mlx5_2`; if NUMA 1 local, prefer `mlx5_3` and `mlx5_4`. This is an example of the method, not a universal device-name rule.
