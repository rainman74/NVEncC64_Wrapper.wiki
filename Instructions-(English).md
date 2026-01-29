# NVEncC Wrapper – User Manual

## 1. Purpose of the Wrapper

This wrapper is designed for automated video transcoding with NVEncC on Windows.
It provides a structured command-line interface that allows complex NVEnc parameters to be applied consistently and transparently.

The wrapper deliberately separates the responsibilities of crop, resolution, scaling, filters, and modes in order to achieve a controlled and predictable processing result.

---

## 2. Basic Operation

The wrapper processes all supported video files in the current working directory.
Files that have already been processed or are already encoded in the target codec are automatically detected and are not encoded again.

Processing follows a fixed sequence:

1. Validation of command-line parameters  
2. Determination of encoder, audio, and quality settings  
3. Determination of crop and resolution parameters  
4. Analysis of filters and modes  
5. Decision whether scaling is required  
6. Passing the final parameters to NVEncC  

Crop, resize, filter, and mode are logically separated and only interact where technically required.

---

## 3. Invocation and Syntax

The wrapper is executed directly in the directory containing the video files to be processed.

**Syntax:**

encoder audio quality crop filter mode decoder

All parameters are positional.
Parameters that are not specified are replaced by internal default values.

**Example:**

hevc ac3 auto auto

---

## 4. Parameter Description

### 4.1 Encoder (Position 1)

The encoder parameter defines the target codec and the associated profile.
Profile, bit depth, and encoder-specific options are set internally.

| Value | Description |
|------|-------------|
| def | Default encoder (HEVC, Main profile) |
| hevc | HEVC encoding |
| he10 | HEVC encoding with 10-bit color depth |
| h264 | AVC encoding |
| av1 | AV1 encoding |

---

### 4.2 Audio (Position 2)

The audio parameter controls how all audio streams are handled.

Re-encoding is performed **only** if the respective source audio stream is not already in the target format.
This applies equally to AC3, AAC, and E-AC3.

| Value | Description |
|------|-------------|
| copy | Copy all audio streams unchanged |
| copy1 | Copy audio stream 1 only |
| copy2 | Copy audio stream 2 only |
| copy12 | Copy audio streams 1 and 2 |
| copy23 | Copy audio streams 2 and 3 |
| ac3 | AC3 encoding (stereo and 5.1) |
| aac | AAC encoding (stereo and ≥5.1, including higher channel counts) |
| eac3 | E-AC3 encoding (stereo and multichannel) |

---

### 4.3 Quality (Position 3)

The quality parameter controls the QVBR value of the video encoder.

| Value | Description |
|------|-------------|
| def | Default quality |
| auto | Automatic quality selection based on the filename |
| hq | High quality |
| uhq | Very high quality |
| lq | Low quality |
| ulq | Very low quality |

---

### 4.4 Crop and Resolution (Position 4)

#### 4.4.1 Automatic Crop

| Value | Description |
|------|-------------|
| auto | Automatic crop detection without scaling |

In automatic mode, the wrapper analyzes the video using ffmpeg cropdetect.
Black bars and tolerable border areas are detected.

The automatic crop mode determines only the required crop values and the resulting native target resolution.
No scaling is triggered by this mode.

---

#### 4.4.2 Fixed Crop Presets (without Scaling)

| Value | Description |
|------|-------------|
| 696 | Vertical crop to 696 pixels |
| 768 | Vertical crop to 768 pixels |
| 800 | Vertical crop to 800 pixels |
| 804 | Vertical crop to 804 pixels |
| 808 | Vertical crop to 808 pixels |
| 812 | Vertical crop to 812 pixels |
| 816 | Vertical crop to 816 pixels |
| 872 | Vertical crop to 872 pixels |
| 960 | Vertical crop to 960 pixels |
| 1012 | Vertical crop to 1012 pixels |
| 1024 | Vertical crop to 1024 pixels |
| 1036 | Vertical crop to 1036 pixels |
| 1040 | Vertical crop to 1040 pixels |

---

#### 4.4.3 Output Resolution Presets (with Scaling)

| Value | Description |
|------|-------------|
| 720 | Scale to 1280 pixels width |
| 720p | Scale to 720 pixels height |
| 720f | Scale to 1280×720 |
| 1080 | Scale to 1920 pixels width |
| 1080p | Scale to 1080 pixels height |
| 1080f | Scale to 1920×1080 |
| 2160 | Scale to 3840 pixels width |
| 2160p | Scale to 2160 pixels height |
| 2160f | Scale to 3840×2160 |
| 1036p | Scale to 1920×1036 |

---

### 4.5 Filter (Position 5)

Filters are applied after crop and, if required, scaling.

| Value | Description |
|------|-------------|
| copy | No filter |
| smooth | Smoothing |
| smooth31 | Stronger smoothing |
| smooth63 | Very strong smoothing |
| nlmeans | NLMeans noise reduction |
| gauss | Gaussian blur |
| gauss5 | Stronger Gaussian blur |
| sharp | Sharpening |
| ss | Smoothing and sharpening |
| denoise | AI-based noise reduction |
| denoisehq | Stronger AI noise reduction |
| artifact | AI-based artifact reduction |
| artifacthq | Stronger AI artifact reduction |
| superres | AI-based upscaling |
| superreshq | High-quality AI upscaling |
| vsr | Video Super Resolution |
| vsrdenoise | VSR with noise reduction |
| vsrartifact | VSR with artifact reduction |

Filters that perform scaling internally fully take over the resize task.

---

### 4.6 Mode (Position 6)

| Value | Description |
|------|-------------|
| copy | No modification |
| deint | Automatic deinterlacing |
| yadif | YADIF deinterlacing |
| yadifbob | YADIF bob deinterlacing |
| double | Frame rate doubling |
| 23fps | Convert to 23.976 fps |
| 25fps | Convert to 25 fps |
| 30fps | Convert to 30 fps |
| 60fps | Convert to 60 fps |
| 29fps | Convert to 29.97 fps |
| 59fps | Convert to 59.94 fps |
| HDRtoSDR | HDR to SDR conversion |
| dv | Dolby Vision passthrough |
| dolby-vision | Dolby Vision passthrough |

---

### 4.7 Decoder (Position 7)

| Value | Description |
|------|-------------|
| def | Default hardware decoding |
| hw | Force hardware decoding |
| sw | Force software decoding |
| auto | Automatic selection |

---

## 5. Resize Logic

The decision whether scaling is performed is based exclusively on the selected parameters.

Scaling is applied only when it is technically required.

| Situation | Behavior |
|----------|----------|
| Automatic crop | No resize |
| Fixed crop without target resolution | No resize |
| Explicit target resolution | Resize required |
| Filter with internal scaling | No additional resize |
| Mode with internal scaling | No additional resize |
| Resize required, no filter scales | High-quality scaler is set |

---

## 6. Debug Mode

Debug mode is used to make internal decisions transparent.

| Value | Description |
|------|-------------|
| DEBUG_AUTOCROP=1 | Debug output enabled |
| DEBUG_AUTOCROP=0 | Debug output disabled |

In debug mode, crop values, target resolutions, resize decisions, and the final NVEnc parameters are printed.

---

## 7. File Handling and Special Cases

### 7.1 Files Already Encoded

| Target codec | Target directory |
|-------------|------------------|
| HEVC | _HEVC |
| AVC | _H264 |
| AV1 | _AV1 |

---

### 7.2 Ambiguous AUTO-CROP Results

Files for which geometry cannot be determined unambiguously are moved to the `_Check` directory.

---

### 7.3 Already Processed Files

If an output file already exists, processing is skipped.

---

## 8. Typical Use Cases

**Archive material**  
Automatic crop, no scaling, optional filters.

**Cinema material**  
Automatic crop to remove letterbox bars, native resolution preserved.

**Upscaling**  
Explicit target resolution combined with AI-based filters.

---

## 9. Summary

| Area | Principle |
|------|----------|
| Crop | Explicit or automatic |
| Resize | Only when required |
| Filter | Separate from geometry |
| Audio | Re-encode only when required |
| Debug | Informational only |
