# TIOVX Color Convert
`tiovxcolorconvert` is used to convert video frames between different video formats.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstBaseTransform
                 ╰──GstTIOVXSiso
                     ╰──GstTIOVXColorconvert
```
## Pad templates
### `sink`
```
video/x-raw
            format: { (string)RGB, (string)RGBx, (string)NV12, (string)I420, (string)Y444 }
            width: [ 1, 2147483647 ]
            height: [ 1, 2147483647 ]
            framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – always

**Direction** – sink

**Object type** – GstPad

### `src`
```
video/x-raw
            format: { (string)RGB, (string)RGBx, (string)NV12, (string)NV21, (string)UYVY, (string)YUY2, (string)I420 }
             width: [ 1, 2147483647 ]
            height: [ 1, 2147483647 ]
            framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – always

**Direction** – src

**Object type** – GstPad

## Properties
### target
```
"target":GstTIOVXColorConvertTarget
```
Target hardware in which the processing will be run.

**Flags** : Read / Write

**Default value** : TIVX_CPU_ID_DSP1 (0)

## Pipeline examples

```
gst-launch-1.0 videotestsrc num-buffers=20 ! "video/x-raw,format=RGB" ! tiovxcolorconvert in-pool-size=4 out-pool-size=4 ! "video/x-raw,format=NV12" ! fakesink
```

```
gst-launch-1.0 videotestsrc num-buffers=20 ! "video/x-raw,format=RGB" ! tiovxcolorconvert in-pool-size=4 out-pool-size=4 ! "video/x-raw,format=NV12" ! tiovxcolorconvert ! "video/x-raw,format=RGB" ! fakesink
```