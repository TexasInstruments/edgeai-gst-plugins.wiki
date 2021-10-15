# TIOVX LDC
`tiovxldc` Lens Distortion Correction using the TIOVX Modules API

## Hierarchy
```GObject
 +----GInitiallyUnowned
       +----GstObject
             +----GstElement
                   +----GstTIOVXSimo
                         +----GstTIOVXLDC
```
## Pad templates
### `src_%u`
**Capabilities:**
```
video/x-raw
           format: { (string)GRAY8, (string)GRAY16_LE, (string)NV12, (string)UYVY }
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
video/x-raw
           format: { (string)GRAY8, (string)GRAY16_LE, (string)NV12, (string)UYVY }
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

## Properties
### dcc-file
TIOVX DCC configuration binary file to be used by this element

**Flags** :  Read / Write / Changeable only in NULL or READY state 

**String**. Default value : NULL

### name
The name of the object.

**Flags** : Read / Write

**String**. Default value : "tiovxldc0"

### parent
The parent of the object

**Flags** : Read / Write

**GstObject**. Default value : N/A

### sensor-name
TIOVX camera sensor name.

**Flags** : Read / Write / Changeable only in NULL or READY state

**String**. Default value : NULL

### target
TIOVX target to use by this element.

**Flags** : Read / Write / Controllable

**Enum "GstTIOVXLDCTarget"**. Default value : 0 ("VPAC_LDC1")
> (0): VPAC_LDC1       - VPAC_LDC1

## Pipeline examples

**Single input**
```
DCC_FILE="/opt/imaging/imx390/dcc_ldc_wdr.bin"
INPUT_FILE="/opt/edgeai-tiovx-modules/data/input/imx390_fisheye_1936x1096_nv12.yuv"
WIDTH=1936
HEIGHT=1096
FORMAT="NV12"
FORMAT_LOWERCASE="nv12"
OUTPUT_FILE="output.raw"
SENSOR="SENSOR_SONY_IMX390_UB953_D3"
IN_POOL_SIZE=4
OUT_POOL_SIZE=4

gst-launch-1.0 filesrc location=${INPUT_FILE} ! \
videoparse format=${FORMAT_LOWERCASE} width=${WIDTH} height=${HEIGHT} ! video/x-raw,width=${WIDTH},height=${HEIGHT},format=${FORMAT} ! \
tiovxldc dcc-file=${DCC_FILE} sensor-name=${SENSOR} in-pool-size=${IN_POOL_SIZE} out-pool-size=${OUT_POOL_SIZE} ! \
filesink location=${OUTPUT_FILE}
```

**Multiple input**
```
DCC_FILE="/opt/imaging/imx390/dcc_ldc_wdr.bin"
INPUT_FILE="/opt/edgeai-tiovx-modules/data/input/imx390_fisheye_1936x1096_nv12.yuv"
WIDTH=1936
HEIGHT=1096
FORMAT="NV12"
FORMAT_LOWERCASE="nv12"
OUTPUT_FILE="output.raw"
SENSOR="SENSOR_SONY_IMX390_UB953_D3"
IN_POOL_SIZE=4
OUT_POOL_SIZE=4

gst-launch-1.0 -e multifilesrc num-buffers=1 \
location=${INPUT_FILE} ! \
video/x-raw,width=${WIDTH},height=${HEIGHT},format=${FORMAT},framerate=30/1 ! \
tiovxldc dcc-file=${DCC_FILE} sensor-name=${SENSOR} in-pool-size=${IN_POOL_SIZE} out-pool-size=${OUT_POOL_SIZE} ! \
filesink location=${OUTPUT_FILE}
```