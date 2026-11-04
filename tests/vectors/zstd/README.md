# zstd golden files

Copied from the Zstandard repository (https://github.com/facebook/zstd,
`tests/golden-*`), which is BSD licensed (Copyright (c) Meta Platforms, Inc.
and affiliates). They are the reference implementation's own conformance
files: `golden-decompression` must decode, `golden-decompression-errors`
must be rejected, and `golden-compression` holds inputs that once broke
encoders. `tests/golden_test.mettle` runs them.
