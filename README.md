# blood-generic-build

Builds an x86-64-v2 (`BLOOD_CPU=x86-64-v2`) Blood compiler and sealed `std-store`
using GitHub Actions, for machines without x86-64-v3 (AVX2/BMI/FMA). It keeps the
baseline x86-64 ISA but enables SSE4.2 and POPCNT, so it is slightly faster than
`generic` without requiring AVX2.

## Run

- Push to `main`, or use **Actions → Build x86-64-v2 Blood compiler → Run workflow**.
- `blood_ref` selects the `anomalyco/blood` tag/branch to build (default `v0.0.30`).

## Download

```sh
gh run download -R BenMcH/blood-generic-build \
  -n blood-x86-64-v2-linux-x86_64 -D /tmp/blood-x86-64-v2
```

The artifact contains `blood-<version>-linux-x86_64-v2.tar.gz` and its SHA-256 file.
Extract it and keep `blood`, `std-store/`, and `share/` together, then put `blood` on your PATH.
