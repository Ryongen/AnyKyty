# kyty

## add Functional

- [Early RELEASE_MEM labels](../../../core/kyty/graphics/guest_gpu/graphicsRun.cpp) (kyty) - a memory label is written when the execute thread records the `RELEASE_MEM`, before the host GPU has run the work it follows, unless an earlier label write is still queued or work that reads or writes guest memory through host imports is still in flight. A title that sees the label can read results before the GPU has produced them; this relies on the page protection of GPU-written ranges to make such reads wait. A reference-clock label (data select 3) records the clock at that point, earlier than the console's end-of-pipe time. Closes when: labels are published at GPU completion without the execute thread waiting for them.
- [REWIND](../../../core/kyty/graphics/guest_gpu/graphicsRun.cpp) (kyty) - the command processor no longer waits for earlier labels to land before a `REWIND`; it asks for the pending submission to be sent and then waits only for the packet's valid bit, as the console does. Closes when: measured that a title never relies on the earlier wait.
