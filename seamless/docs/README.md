# seamless

`SeamlessCloner(width, height)` prepares the solver for one patch size (at least 6 x 6).
`clone(patch, picture, picture_width, picture_height, center_x, center_y, channels=3)` pastes into
`picture` in place; `close()` frees the memory. Errors are `ValueError`.

As in OpenCV with a full mask, the outer ring of the patch is not used and the next ring keeps the
picture's pixels. Irregular masks and the mixed / monochrome modes are not implemented.

## Speed

One thread, `--release`, 2x Xeon E5-2686 v4, per 3-channel clone: 256 px about 120 ms, 400 px about
150 ms, 512 px about 265 ms.
