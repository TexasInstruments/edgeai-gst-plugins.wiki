## Zero Copy Configuration

OpenVX graphs require special memory wrapped in a vx_image to operate. In order to avoid unnecessary memory copies GstTIOVX makes use of the standard GStreamer allocation handshaking mechanism. The following subsections describe in more detail this process.

### Buffer Pool

Memory allocation is an expensive, non-deterministic process. It is desirable to minimize allocations during runtime. One pattern to achieve this is the well known Object Pool. GStreamer implements this via the GstBufferPool. By specializing this class we allocate a set of buffers during pipeline startup and recycle these during normal operation. By installing a custom allocator to this pool, we ensure that the memory fulfills all the requirements given by the OpenVX nodes.

[[assets/bufferpool_structure.jpg]]

### Allocator Negotiation

In order to share this buffer pool with upstream elements GstTIOVX must participate in the allocator negotiation process. The following diagram details this process. Note that the sequence applies regardless of the element topology, because the pads have been treated as independent actors.

[[assets/allocator_negotiation_interaction.jpg]]