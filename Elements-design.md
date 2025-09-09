This project's implementation has a hierarchical design, where elements’ common functionalities are factored out into a base class that also serves as a template for its child elements. 

The following diagram shows this hierarchical structure:

[[assets/class_structure.jpg]]

Information about each base class and its element can be found here:

## [GstTIOVXSiso](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/GstTIOVXSiso)
  * ### [tiovxcolorconvert](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxcolorconvert)
  * ### [tiovxdlpreproc](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxdlpreproc)
## [GstTIOVXSimo](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/GstTIOVXSimo)
  * ### [tiovxmultiscaler](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxmultiscaler)
  * ### [tiovxisp](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxisp)
  * ### [tiovxldc](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxldc)
## [GstTIOVXMiso](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/GstTIOVXMiso)
  * ### [tiovxmosaic](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxmosaic)
  * ### [tiovxdlcolorblend](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tiovxdlcolorblend)

***

Memory management is explained here:

## [Memory allocation](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/Memory-allocation)


***

Context initialization is handled using a singleton, more information about it can be found here:

## [Context singleton](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/TIOVX-context-singleton)
