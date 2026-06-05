# Mooncake Review Validation

## EP and PG

For Mooncake EP or PG changes, prefer the wheel-side full EP test:

```bash
TORCH_LIB=$(python -c 'import torch, os; print(os.path.join(os.path.dirname(torch.__file__), "lib"))')
export LD_LIBRARY_PATH=build/mooncake-common:/usr/local/cuda-12.8/lib64:mooncake-wheel/mooncake:$TORCH_LIB:${LD_LIBRARY_PATH:-}
export PYTHONPATH=mooncake-wheel:mooncake-wheel/tests
export DEVICE_FILTER=mlx5_1,mlx5_2,mlx5_3,mlx5_4
export MASTER_ADDR=127.0.0.1
export MASTER_PORT=8361
python mooncake-wheel/tests/test_mooncake_ep.py
```

`mooncake-ep/tests/test_ep_grid.py` is useful as an additional grid or smoke test, but it is not a substitute for `mooncake-wheel/tests/test_mooncake_ep.py`.

## Transfer Engine And tebench

Choose validation according to the touched surface:

- TE core/RDMA path: run relevant unit tests and tebench.
- Device transport changes: build CUDA examples and run any added device examples if the build supports them.
- Metadata/RPC changes: include P2P handshake or configured metadata-server tests.
- Wheel-facing TE changes: run wheel build and import tests.

For tebench, start small and record whether failures are transfer correctness or environment/handshake:

```bash
./build/mooncake-transfer-engine/benchmark/tebench \
  --backend=classic \
  --seg_type=DRAM \
  --xport_type=rdma \
  --total_buffer_size=67108864 \
  --start_block_size=4096 \
  --max_block_size=4096 \
  --duration=1
```

If tebench fails with endpoint or metadata handshake errors such as `received packet mismatch`, classify it as environment-unresolved until the qjh005/qjh006 pair is known-good for that exact mode.
