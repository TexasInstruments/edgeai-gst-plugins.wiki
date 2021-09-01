## `GstTIOVXSimo`
This class inherits from `GstElement`, and it serves as a base class for all the elements that have a **Single input, Multiple output** structure (1 to many).

### Members
* vx_context context;
* vx_graph graph;
* vx_node node;
* vx_reference input_refs;
* vx_reference *output_refs;
* guint in_batch_size;
* GstTIOVXPad *sinkpad;
* GList *srcpads;
* GstTIOVXContext *tiovx_context;

### Methods

### Virtual Methods
* `init_module`: Required.
    
> Subclasses must override to init the element-specific module.

* `create_graph`: Required.

> Subclasses must override to init the element-specific graph.

* `get_node_info`: Required.

> Subclasses must override to return node information on the element-specific node parameters.

* `configure_module`: Optional.

> Subclasses may override to release vx_image memory allocated and do module configuration prior to starting the process graph if needed.

* `release_buffer`: Required.

> Subclasses must override to release vx_image memory allocated.

* `deinit_module`: Required.

> Subclasses must override to deinit the element-specific module.

* `get_size_from_caps`: Optional.

> Subclasses can override this to change how the size is calculated from the caps. By default it will assume that caps are from a video stream.

* `get_reference_from_caps`: Optional.

>Subclasses can override to provide a valid vx_reference from a set of caps. The parent class will take ownership of the reference.

* `fixate_caps`: Optional.

>Subclasses may override to manage custom implementation of caps events. Default implementation is to use gst_caps_fixate() to obtain caps that will be used in the sink pads.

### Properties

### Diagram

### Elements
* [`tiovxdlmultiscaler`](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxmultiscaler)