# kyty

## add Functional

- [Early RELEASE_MEM labels](../../../core/kyty/graphics/guest_gpu/graphicsRun.cpp) (kyty) - with `KYTY_EARLY_LABELS=1` (off by default) a memory label is written when the execute thread records the `RELEASE_MEM`, before the host GPU has run the work it follows, unless an earlier label write is still queued or work that reads or writes guest memory through host imports is still in flight. A title that sees the label can read results before the GPU has produced them; this relies on the page protection of GPU-written ranges to make such reads wait. Reference-clock labels (data select 3) keep the normal path. `kyty_shim_cross_queue_label_order` and `kyty_shim_gpu_ordered_release_mem` fail with it on, as they check the deferred and GPU-ordered label paths that it skips. Closes when: labels are published at GPU completion without the execute thread waiting for them.
