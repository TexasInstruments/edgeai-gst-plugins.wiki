# TIOVX Multi Scaler
`tiovxvmultiscaler` is used to convert video frames between different video formats.

## Hierarchy
```
GObject
 ╰──GInitiallyUnowned
     ╰──GstObject
         ╰──GstElement
             ╰──GstTIOVXSimo
                 ╰──tiovxmultiscaler
```
## Pad templates
### `sink`
```
video/x-raw:
         format: { NV12 }
          width: [ 1, ? ]
         height: [ 1, ? ]
      framerate: [ 0/1, ?/1 ]
```
**Presence** – always

**Direction** – sink

**Object type** – GstPad

### `src`
```
video/x-raw:
         format: { NV12 }
          width: [ 1, ? ]
         height: [ 1, ? ]
      framerate: [ 0/1, ?/1 ]
```
**Presence** – request

**Direction** – src

**Object type** – GstTIOVXMultiscalerPad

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