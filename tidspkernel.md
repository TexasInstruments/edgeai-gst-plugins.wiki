
# TI DSP Kernel
`tidspkernel` runs STFT, ISTFT and deinterleave/interleave signal-processing kernels on the C7x DSP over RPMsg, using DMA-BUF buffers so the DSP reads and writes shared memory directly.

## Hierarchy
```
GObject
 +----GInitiallyUnowned
       +----GstObject
             +----GstElement
                   +----GstBaseTransform
                         +----GstDspKernel
```
## Pad templates
### `sink`
```
      audio/x-raw
               format: { (string)S16LE, (string)F32LE }
                 rate: [ 1, 2147483647 ]
             channels: [ 1, 2147483647 ]
      application/octet-stream
```
**Availability** – always

**Direction** – sink

**Object type** – GstPad

### `src`
```
      audio/x-raw
               format: { (string)S16LE, (string)F32LE }
                 rate: [ 1, 2147483647 ]
             channels: [ 1, 2147483647 ]
      application/octet-stream
```
**Availability** – always

**Direction** – src

**Object type** – GstPad

## Message types (`msg-type`)
| Value | Operation | Input | Output |
|---|---|---|---|
| `0x1020` | STFT | S16LE mono audio | spectral frames, `model-elems` floats per frame |
| `0x1030` | ISTFT | spectral frames | S16LE mono audio |
| `0x1040` | Deinterleave / interleave | spectral frames | reordered spectral frames (`interleave-direction` selects the direction) |

If `msg-type` is left at its default, it is inferred from the element's name when the name ends in `stft`, `istft`, `deinterleave` or `interleave`.

## Properties
### batch-size
Frames per batch (for STFT/ISTFT) - optional, 0 = process all frames

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 8192

**Default**: 0

### chunking-mode
-1 = auto-detect from window-frames vs internal threshold (default), 0 = force plain windowing, 1 = force overlap-save.

**flags**: readable, writable

**Integer** Range: -1 - 1

**Default**: -1

### fft-size
FFT size in samples (for STFT/ISTFT) - REQUIRED, must be > 0

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 8192

**Default**: 0

### hop-size
Hop size between frames (for STFT/ISTFT) - REQUIRED, must be > 0

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 8192

**Default**: 0

### interleave-direction
For msg-type=0x1040 (De/Interleave): 0=deinterleave, 1=interleave

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 4294967295

**Default**: 0

### max-stream-samples
Upper bound on audio samples for one overlap-save chunked STFT stream (start to EOS) - REQUIRED (> 0) when chunking is active.

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 4294967295

**Default**: 0

### model-elems
Spectral elements per frame; 0 = derive from fft-size using the GCRN formula (fft-size/2+1)*2, non-zero = used as-is (e.g. 64 for YAMNet)

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 4294967295

**Default**: 0

### model-path
TVM artifacts directory. Its path is matched, case-insensitive, against the known-model table below; a match overrides `selected-model` and `model-elems`.

**flags**: readable, writable

**String**

**Default**: ""

### msg-type
IPC message type (0x1020=STFT, 0x1030=ISTFT, 0x1040=De/Interleave)

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 4294967295

**Default**: 0

### overlap-frames
Overlap-save overlap amount in frames, used only when overlap-save chunking is active. Default (100) matches GCRN.

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 8192

**Default**: 100

### selected-model
Firmware ModelId sent in STFT/ISTFT requests (0=DCCRN, 1=GTCRN, 2=GCRN, 3=VGGISH, 4=YAMNET).

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 4294967295

**Default**: 2

### window-frames
Total frames to accumulate (for STFT/ISTFT) - REQUIRED, must be > 0. Values above 256 turn on overlap-save chunking (see `chunking-mode`).

**flags**: readable, writable

**Unsigned Integer** Range: 0 - 8192

**Default**: 0

## Known-model table
`model-path` is matched by case-insensitive substring. A match sets `selected-model` and `model-elems` together; a path that matches nothing keeps the property values as set.

| Name matched in path | `selected-model` | `model-elems` |
|---|---|---|
| `dccrn` | 0 | 514 |
| `gtcrn` | 1 | 514 |
| `gcrn` | 2 | 322 |
| `vggish` | 3 | 64 |
| `yamnet` | 4 | 64 |

## Overlap-save chunking
Active when `window-frames` is above 256 (or `chunking-mode=1`). The whole input stream is accumulated and processed at EOS, in chunks that share `overlap-frames` of context; the reconstructed output is trimmed back to the input length. `max-stream-samples` bounds how much memory is reserved for the accumulated stream and must be set to at least the padded length of the input when chunking is active, or `start()` fails.

## Pipeline examples

### STFT → deinterleave → inference → interleave → ISTFT (speech enhancement)
```bash
gst-launch-1.0 -v                                                                                  \
filesrc location=/usr/share/tvm_inference/input/input_audio.wav ! wavparse ! audioconvert !        \
audio/x-raw,format=S16LE,rate=16000,channels=1 !                                                   \
tidspkernel name=stft msg-type=0x1020 model-path=/usr/share/tvm_inference/artifacts/gcrn            \
    hop-size=160 fft-size=320 window-frames=401 batch-size=64 max-stream-samples=160480 !           \
tidspkernel name=deinterleave msg-type=0x1040 interleave-direction=0                                \
    model-path=/usr/share/tvm_inference/artifacts/gcrn fft-size=320 window-frames=401 !             \
titvm model-path=/usr/share/tvm_inference/artifacts/gcrn !                                          \
tidspkernel name=interleave msg-type=0x1040 interleave-direction=1                                  \
    model-path=/usr/share/tvm_inference/artifacts/gcrn fft-size=320 window-frames=401 !              \
tidspkernel name=istft msg-type=0x1030 model-path=/usr/share/tvm_inference/artifacts/gcrn           \
    hop-size=160 fft-size=320 window-frames=401 batch-size=64 max-stream-samples=160480 !           \
audio/x-raw,format=S16LE,rate=16000,channels=1 ! wavenc ! filesink location=/tmp/enhanced.wav
```

### STFT only, feeding a classifier (window-frames below 256, no chunking needed)
```bash
gst-launch-1.0 -v filesrc location=/usr/share/tvm_inference/input/urbansound_16k.wav ! wavparse !   \
audio/x-raw,format=S16LE,rate=16000,channels=1 !                                                    \
tidspkernel name=stft msg-type=0x1020 model-path=/usr/share/tvm_inference/artifacts/yamnet          \
    hop-size=160 window-frames=96 batch-size=64 !                                                   \
titvm model-path=/usr/share/tvm_inference/artifacts/yamnet                                          \
    class-map-path=/usr/share/tvm_inference/labels/yamnet_label_list.txt top-k=3 !                  \
fakesink
```
