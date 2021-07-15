Memory allocation is an expensive, non-deterministic process. It is desirable to minimize allocations during runtime. One pattern to achieve this is the well known Object Pool. GStreamer implements this via the `GstBufferPool`. 


The `GstTIOVXBufferPool` inherits directly from `GstBufferPool` from which it overrides the following methods:

* `alloc_buffer`
* `free_buffer`
* `set_config`

By specializing this class we allocate a set of buffers during pipeline startup and recycle these during normal operation.

`GstTIOVXBufferPool` uses a custom allocator `GstTIOVXAllocator` that inherits from `GstDmaBufAllocator` and overrides the following methods:

* `alloc`
* `free`

By installing a custom allocator to this pool, we ensure that the memory fulfills all the requirements given by the OpenVX nodes.
