# ladder-filter-testbench-model-vcvrack

Optional VCV Rack Fundamental model package for `ladder-filter-testbench`.

## Model Summary

This package wraps the Fundamental VCF implementation from VCV Rack and exposes
it through `ladder-filter-testbench`'s `LadderFilter` interface.

Repository contents:
- `ladder_filter.hpp` / `ladder_filter.cpp`: wrapper and implementation bridge
- `stubs/rack.hpp`: minimal Rack API shim used by the wrapper
- `CMakeLists.txt`: VCV Rack model integration for the testbench target
- `.gitmodules`: upstream Fundamental dependency location under
  `lib/VCVRack-Fundamental/`

This repository is intended to be cloned directly into:

```text
models/vcvrack/
```

The upstream VCV Rack Fundamental tree is expected at:

```text
lib/VCVRack-Fundamental/
```

## Using This Model From The Main Repository

From the main `ladder-filter-testbench/` directory:

```bash
git clone https://github.com/oyama/ladder-filter-testbench-model-vcvrack models/vcvrack
git -C models/vcvrack submodule update --init --recursive
```

Then add or uncomment the corresponding model registration in the main
repository's top-level `CMakeLists.txt`:

```cmake
testbench_register_model(vcvrack TARGET vcvrack_model)
```

Finally, re-run CMake in the main repository.

## Notes

- This repository contains the integration layer and minimal Rack stubs only.
- VCV Rack Fundamental keeps its own GPL and artwork/name restrictions.
