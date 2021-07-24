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
### target
```
"target": 
```
Target hardware in which the processing will be run.

**Flags** : Read / Write

**Default value** : 

## Pipeline examples

```

```

```

```