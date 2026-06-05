# Mooncake Build And Wheel Validation

Use the normal CUDA/EP build path first:

```bash
source /home/yuechen/miniconda3/etc/profile.d/conda.sh
conda activate mooncake
export PATH=/usr/local/cuda-12.8/bin:$PATH
export LD_LIBRARY_PATH=/usr/local/cuda-12.8/lib64:${LD_LIBRARY_PATH:-}
export LIBRARY_PATH=/usr/local/cuda-12.8/targets/x86_64-linux/lib/stubs:${LIBRARY_PATH:-}

cmake -G Ninja -B build -S . \
  -DUSE_CUDA=ON \
  -DWITH_EP=ON \
  -DBUILD_EXAMPLES=ON \
  -DUSE_HTTP=ON \
  -DCMAKE_BUILD_TYPE=Release \
  -DENABLE_DEBUG_SYMBOLS=OFF
cmake --build build --parallel 32
```

If `BUILD_EXAMPLES=ON` fails, record it as a build-system issue. Disabling examples is only a temporary diagnostic step and does not count as full build or wheel validation.

If linking cannot find `-lcuda`, ensure CUDA driver stubs are in `LIBRARY_PATH`. Do not confuse link-time stub visibility with runtime driver availability.

For packaging-sensitive changes, run the normal wheel script and install the result:

```bash
PYTHON_VERSION=3.12 OUTPUT_DIR=dist-pr BUILD_DIR=build ./scripts/build_wheel.sh
pip install --force-reinstall dist-pr/*.whl
```

`scripts/build_wheel.sh` expects artifacts such as `build/mooncake-transfer-engine/example/transfer_engine_bench`. If examples were disabled, wheel failure at that copy step is expected and the wheel path remains unverified.

At minimum, verify package imports:

```bash
python -c 'import mooncake.engine; import mooncake.ep; import mooncake.pg'
```
