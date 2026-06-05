# Mooncake Review Environment

Run these checks on the machine that will execute tests:

```bash
hostname
nvidia-smi -L
lsmod | grep -E "nvidia|nvidia_peermem|mlx5"
ls -l /dev/nvidia* /dev/infiniband/* 2>&1 | head
ibv_devices
python -c 'import torch; print(torch.__version__, torch.cuda.is_available(), torch.cuda.device_count())'
```

For IBGDA EP tests, `nvidia`, `nvidia_uvm`, and `nvidia_peermem` must be loaded, `/dev/nvidia*` must exist, and PyTorch must see CUDA devices.

If `nvidia-smi` fails or `modprobe nvidia` says the module is missing, inspect driver/DKMS state:

```bash
uname -r
dkms status
dpkg -l | grep -E "nvidia-dkms|nvidia-driver|nvidia-kernel|fabricmanager|libnvidia-compute"
find /lib/modules/$(uname -r) -name "nvidia*.ko*" -print
```

On the qjh005/qjh006 review machines, compare the broken host with the known-good host before attributing driver failures to the PR. Avoid mixing ordinary and server NVIDIA packages without checking package state, DKMS module availability, and loaded module versions.

If EP logs contain these, treat IBGDA as unavailable until the environment is fixed:

```text
Failed to register MMIO memory
Failed to create UAR
Failed to create QP
```

After fixing IBGDA or NVIDIA driver state, rerun the full wheel-side EP test. A fallback failure in an IBGDA-disabled environment is a valid robustness observation, but it is not proof that a TE or Device API PR broke the fast path.
