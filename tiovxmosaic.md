# TIOVX Mosaic
`tiovxmosaic` Displays multiple input sources in a mosaic pattern using the TIOVX Modules API.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstAggregator
                 ╰──GstTIOVXMiso
                     ╰──GstTIOVXMosaic
```
## Pad templates
### `src`
```
video/x-raw
            format: { (string)NV12, (string)GRAY8, (string)GRAY16_LE }
            width: [ 1, 8192 ]
            height: [ 1, 8192 ]
            framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – always

**Direction** – src

**Object type** – GstTIOVXMisoPad

**Pad Properties**
* emit-signals: Send signals to signal data consumption

**Flags** : Read / Write

**Boolean.**

**Default value** : false

* pool-size: Pool size of the internal buffer pool

**Flags** : Read / Write / Controllable

**Integer. Range: 2 - 16**

**Default value** : 2

### `sink_%u`
**Capabilities:**
```
video/x-raw
            format: { (string)NV12, (string)GRAY8, (string)GRAY16_LE }
            width: [ 1, 8192 ]
            height: [ 1, 8192 ]
            framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – On Request

**Direction** – sink

**Object type** – GstTIOVXMosaicPad

**Pad Properties**
* emit-signals: Send signals to signal data consumption

**Flags** : Read / Write

**Boolean.**

**Default value** : false

* height: Height of the image. Cannot be smaller than 1/4 of the input hieght or larger than the input height.
Set to 0 to default to the input height

**Flags** : Read / Write

**Unsigned Integer. Range: 0 - 4294967295**

**Default value** : 0

* pool-size: Pool size of the internal buffer pool

**Flags** : Read / Write / Controllable

**Integer. Range: 2 - 16**

**Default value** : 2

* startx: Starting X coordinate of the image

**Flags** : Read / Write

**Unsigned Integer. Range: 0 - 4294967295**

**Default value** : 0

* width: Width of the image. Cannot be smaller than 1/4 of the input width or larger than the input width.
Set to 0 to default to the input width

**Flags** : Read / Write

**Unsigned Integer. Range: 0 - 4294967295**

**Default value** : 0

## Properties

## Pipeline examples

```
gst-launch-1.0 videotestsrc is-live=true num-buffers=5 ! "video/x-raw,format=NV12,width=1920,height=1080" ! \
tiovxmosaic ! filesink location=mosaic_out_nv12_1_input.yuv -e -v
```

```

```