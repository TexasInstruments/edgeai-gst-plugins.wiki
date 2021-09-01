# TIOVX Mosaic
`tiovxmosaic` Displays multiple input sources in a mosaic pattern using the TIOVX Modules API.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstTIOVXMiso
                 ╰──GstTIOVXMosaic
```
## Pad templates
### `sink_%d`
```
video/x-raw
                 format: { (string)NV12, (string)GRAY8 }
                  width: [ 1, 8192 ]
                 height: [ 1, 8192 ]
              framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – request

**Direction** – sink

**Object type** – GstPad

### `background`
```
video/x-raw
                 format: { (string)NV12, (string)GRAY8 }
                  width: [ 1, 8192 ]
                 height: [ 1, 8192 ]
              framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – request

**Direction** – sink

**Object type** – GstPad

### `src`
```
video/x-raw
                 format: { (string)NV12, (string)GRAY8 }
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