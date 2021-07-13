This project's implementation has a hierarchical design, where elements’ common functionalities are factored out into a base class that also serves as a template for its child elements. 

The base classes implemented are `GstTIOVXSiSo`, `GstTIOVXSiMo`, `GstTIOVXMiSo` these classes are explained with more detail next.

## `GstTIOVXSiSo`
This class inherits from `GstBaseTransform`, and it serves as a base class for all the elements that have a **Single input, Single output** structure.

The methods that this class overrides from `GstBaseTransform` are the following:

* `Set_caps`
* `Stop`
* `Decide_allocation`
* `Propose_allocation`
* `Transform`

This class also defines a set of virtual methods to be implemented by its child classes, these methods are:  

* `init_module`
* `create_graph`
* `get_node_info`
* `release_buffer`
* `deinit_module`

The elements that implement these methods by inheriting from this class are the following:

* `GstTIOVXVideoConvert`
