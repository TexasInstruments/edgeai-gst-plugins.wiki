# TIOVX Video Convert
`tiovxvideoconvert` is used to convert video frames between different video formats.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstBaseTransform
                 ╰──GstTIOVXSiso
                     ╰──tiovxvideoconvert
```
## Pad templates
### `sink`
```
video/x-raw:
         format: { RGB, RGBx, NV12, NV21, UYVY, YUY2, I420 }
          width: [ 1, 2147483647 ]
         height: [ 1, 2147483647 ]
      framerate: [ 0/1, 2147483647/1 ]
```
**Presence** – always

**Direction** – sink

**Object type** – GstPad

### `src`
```
video/x-raw:
         format: { RGB, RGBx, NV12, I420, Y444 }
          width: [ 1, 2147483647 ]
         height: [ 1, ?2147483647 ]
      framerate: [ 0/1, 2147483647/1 ]
```
**Presence** – always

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
gst-launch-1.0 videotestsrc num-buffers=20 ! "video/x-raw,format=RGB" ! tiovxvideoconvert in-pool-size=4 out-pool-size=4 ! "video/x-raw,format=NV12" ! fakesink
```

```
gst-launch-1.0 videotestsrc num-buffers=20 ! "video/x-raw,format=RGB" ! tiovx-videoconvert in-pool-size=4 out-pool-size=4 ! "video/x-raw,format=NV12" ! tiovx-videoconvert ! "video/x-raw,format=RGB" ! fakesink
```