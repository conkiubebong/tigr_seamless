# tigr_seamless

Seamless (Poisson) cloning in pure Tigr: `cv2.seamlessClone` with `NORMAL_CLONE` and a mask that covers
the whole patch, solved exactly with a sine transform (SIMD).

```sh
daomai install tigr_seamless
```

```python
from seamless import SeamlessCloner

cloner: SeamlessCloner = SeamlessCloner(patch_w, patch_h)   # once per patch size
try:
    cloner.clone(patch, picture, picture_w, picture_h, centre_x, centre_y)   # picture changes in place
finally:
    cloner.close()
```

Tests: `daomai run --path . tests/test_seamless.tg`; benchmark:
`daomai build tests/bench.tg --release --path . -o work\bench.exe`.

Functions and measured times: [seamless/docs/README.md](seamless/docs/README.md). No dependencies.

## Licence

[MIT](seamless/LICENSE-MIT) or [Apache-2.0](seamless/LICENSE-APACHE), at your option. Upstream notices:
[seamless/LICENSE-UPSTREAM](seamless/LICENSE-UPSTREAM).
