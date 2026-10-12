# TI TVM
`titvm` runs a TVM-compiled model, either through a persistent model daemon over a Unix socket or, when no daemon is reachable, in-process on the C7x via the TVM runtime. Input and output shapes are read from the model's `deploy_graph.json`, so a buffer whose size does not match the model's expected input is rejected.

## Hierarchy
```
GObject
 +----GInitiallyUnowned
       +----GstObject
             +----GstElement
                   +----GstBaseTransform
                         +----GstTiTvm
```
## Pad templates
### `sink`
```
      application/octet-stream
```
**Availability** – always

**Direction** – sink

**Object type** – GstPad

### `src`
```
      application/octet-stream
```
**Availability** – always

**Direction** – src

**Object type** – GstPad

Input and output tensors are float32. `titvm` is normally placed directly after a `tidspkernel` STFT stage, and directly before a `tidspkernel` deinterleave stage (for enhancement) or a sink (for classification).

## Properties
### class-map-path
Optional: YAML file of ordered class names (e.g. yamnet_class_map.yml) for live top-k prediction printing. Empty (default) disables printing. A plain text file, one class name per line, is also accepted.

**flags**: readable, writable

**String**

**Default**: ""

### daemon-timeout-ms
Deadline in ms for each request/response exchange with the model daemon

**flags**: readable, writable

**Unsigned Integer** Range: 1 - 2147483647

**Default**: 30000

### model-path
Path to TVM artifacts directory, containing `deploy_graph.json`, `deploy_lib.so` and `deploy_param.params`.

**flags**: readable, writable

**String**

**Default**: ""

### top-k
Number of top predictions to print per window when class-map-path is set

**flags**: readable, writable

**Unsigned Integer** Range: 1 - 521

**Default**: 3

## Model artifacts
`model-path` must point at a directory containing:
```
deploy_graph.json     graph description; input and output shapes are read from attrs.shape
deploy_lib.so         compiled model library
deploy_param.params   model weights
```

## Execution path
On start, the element first tries to connect to the model daemon at `/var/run/tvm-inference.sock` with a PING/PONG handshake, then sends the model path to load. If the daemon answers, every inference for that element goes over the socket. If the daemon does not answer within `daemon-timeout-ms`, the element loads the model in-process instead and runs it through the TVM runtime on the C7x. If an inference exchange with the daemon fails, the element returns a flow error and does not fall back to in-process.

## Pipeline examples

### Speech enhancement (GCRN)
```bash
titvm model-path=/usr/share/tvm_inference/artifacts/gcrn
```
Placed between a `tidspkernel` deinterleave stage and a `tidspkernel` interleave stage — see the full chain on the [tidspkernel](https://github.com/TexasInstruments/edgeai-gst-plugins/wiki/tidspkernel) page.

### Audio event classification (YAMNet), with live top-k printing
```bash
gst-launch-1.0 -v filesrc location=/usr/share/tvm_inference/input/urbansound_16k.wav ! wavparse !  \
audio/x-raw,format=S16LE,rate=16000,channels=1 !                                                   \
tidspkernel name=stft msg-type=0x1020 model-path=/usr/share/tvm_inference/artifacts/yamnet         \
    hop-size=160 window-frames=96 batch-size=64 !                                                  \
titvm model-path=/usr/share/tvm_inference/artifacts/yamnet                                         \
    class-map-path=/usr/share/tvm_inference/labels/yamnet_label_list.txt top-k=3 !                 \
fakesink
```
Printed output looks like:
```
[TVM] Live top-3 prediction printing enabled (521 classes from /usr/share/tvm_inference/labels/yamnet_label_list.txt)
  Top-3 predictions for window 1:
    1. <class name>: <score>
    2. <class name>: <score>
    3. <class name>: <score>
```