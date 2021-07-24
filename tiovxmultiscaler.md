# TIOVX Multi Scaler
`tiovxvmultiscaler` is used to convert video frames between different video formats.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstTIOVXSimo
                 ╰──GstTIOVXMultiScaler
```
## Pad templates
### `sink`
```
video/x-raw
            format: { (string)NV12, (string)GRAY8, (string)GRAY16 }
            width: [ 1, 2147483647 ]
            height: [ 1, 2147483647 ]
            framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – always

**Direction** – sink

**Object type** – GstTIOVXPad

**Pad Properties**
* pool-size: Size of the buffer pool

**Flags** : Read / Write

**Unsigned Integer. Range: 2 - 16.**
**Default value** : 2

### `src`
```
video/x-raw
            format: { (string)NV12, (string)GRAY8, (string)GRAY16 }
            width: [ 1, 2147483647 ]
            height: [ 1, 2147483647 ]
            framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – On Request

**Direction** – src

**Object type** – GstTIOVXPad

**Pad Properties**
* pool-size: Size of the buffer pool

**Flags** : Read / Write

**Unsigned Integer. Range: 2 - 16.**

**Default value** : 2

## Properties
### name
The name of the object

**String**

**Default value** : "tiovxmultiscaler0"

### parent
The parent of the object

**Flags** : Read / Write

**GstObject**

**Default value** : N/A

### target
TIOVX target to use by this element

**Flags** : Read / Write

**Enum**

Enum "GstTIOVXColorConvertTarget
> (0): VPAC_MSC1

> (1): VPAC_MSC2

**Default value** : VPAC_MSC1 (0)

## Pipeline examples

```
gst-launch-1.0 videotestsrc is-live=true num-buffers=5 ! "video/x-raw,format=NV12,width=1280,height=720" ! tiovxmultiscaler name=multi multi. ! "video/x-raw,format=NV12,width=640,height=480" ! fakesink silent=false -v
```

```
gst-launch-1.0 videotestsrc is-live=true num-buffers=5 ! "video/x-raw,width=1280,height=720"  ! tiovxmultiscaler name=multi multi.src_0 ! queue ! "video/x-raw,width=640,height=480,framerate=10/1" ! identity silent=false ! filesink location=/tmp/640x480.raw   multi.src_1 ! queue ! "video/x-raw,width=320,height=240,framerate=10/1" ! identity silent=false ! filesink location=/tmp/320x240.raw
```