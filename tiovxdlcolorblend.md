# TIOVX DL Color Blend
`tiovxdlcolorblend` Applies a mask defined by an input tensor over an input image using the TIOVX Modules API.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstTIOVXMiso
                 ╰──GstTIOVXDLColorBlend
```
## Pad templates
### `sink`
```
video/x-raw
                 format: { (string)RGB, (string)NV12 }
                  width: [ 1, 8192 ]
                 height: [ 1, 8192 ]
              framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – always

**Direction** – sink

**Object type** – GstPad

### `tensor`
```
      application/x-tensor-tiovx
               num-dims: 3
           tensor-width: [ 1, 8192 ]
          tensor-height: [ 1, 8192 ]
              data-type: [ 2, 10 ]
```
**Availability** – always

**Direction** – sink

**Object type** – GstPad

### `src`
```
video/x-raw
                 format: { (string)RGB, (string)NV12 }
                  width: [ 1, 8192 ]
                 height: [ 1, 8192 ]
              framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – always

**Direction** – src

**Object type** – GstPad

## Properties

## Pipeline examples

```

```

```

```