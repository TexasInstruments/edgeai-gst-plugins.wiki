# TIOVX ISP
`tiovxisp` Image Signal Processing using the TIOVX Modules API.

## Hierarchy
```
GObject
 +----GInitiallyUnowned
       +----GstObject
             +----GstElement
                   +----GstTIOVXSimo
                         +----GstTIOVXISP
```
## Pad templates
### `src_%u`
**Capabilities:**
```
video/x-raw
           format: { (string)GRAY8, (string)GRAY16_LE, (string)NV12, (string)I420 }
            width: [ 1, 8192 ]
           height: [ 1, 8192 ]
        framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – On request

**Direction** – src

**Object type** – GstTIOVXPad

**Pad Properties**
```
pool-size : Size of the buffer pool
            flags: readable, writable
            Unsigned Integer. Range: 2 - 16 Default: 2 
```

### `sink`
**Capabilities:**
```
video/x-bayer
           format: { (string)bggr, (string)gbrg, (string)grbg, (string)rggb, (string)bggr16, (string)gbrg16, (string)grbg16, (string)rggb16 }
            width: [ 1, 8192 ]
           height: [ 1, 8192 ]
        framerate: [ 0/1, 2147483647/1 ]
```
**Availability** – Always

**Direction** – sink

**Object type** – GstTIOVXPad

**Pad Properties**
```
pool-size : Size of the buffer pool
            flags: readable, writable
            Unsigned Integer. Range: 2 - 16 Default: 2 
```