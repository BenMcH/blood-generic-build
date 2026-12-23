# blood-generic-build

Builds a baseline x86-64 (`BLOOD_CPU=generic`) Blood compiler and sealed `std-store`
using GitHub Actions, for machines without x86-64-v3 (AVX2/BMI/FMA).

## Run

- Push to `main`, or use **Actions → Build generic Blood compiler → Run workflow**.
- `blood_ref` selects the `anomalyco/blood` tag/branch to build (default `v0.0.19`).

## Download

```sh
gh run download -R BenMcH/blood-generic-build \
  -n blood-generic-linux-x86_64 -D /tmp/blood-generic
```

The artifact contains `blood-<version>-linux-x86_64-generic.tar.gz` and its SHA-256 file.
Extract it and keep `blood`, `std-store/`, and `share/` together, then put `blood` on your PATH.
