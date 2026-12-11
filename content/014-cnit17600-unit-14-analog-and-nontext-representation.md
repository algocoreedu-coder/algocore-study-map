# CNIT 17600 · Unit 14 — Analog and Nontext Representation

Trace how images, sound, and video become stored data. Calculate the raw payload first, then explain how compression, codecs, containers, and output devices affect its use.

## Key Concepts

### 1. Compression and raster data

- `Lossless compression` reconstructs the exact input. `Lossy compression` reconstructs an approximation after discarding or representing some detail more coarsely. Predictable information can be represented more compactly. The size gain depends on the data and the chosen coding.
- `Run-length encoding (RLE)` stores each run as a count and symbol in the lecture's scheme. Decode by repeating each symbol. Long runs save space. Many short runs add overhead.
- A `raster` stores a pixel grid. Row-major order reads each row from left to right. At `b` bits per sample there are up to `2^b` values or palette indices. One-bit monochrome has `2` values, four-bit grayscale has `16` levels, and eight-bit grayscale has `256`. Direct RGB with eight bits per channel uses `24` bits per pixel and permits `16,777,216` channel combinations. RGB adds light from the three channels.
- For a packed raw raster, use `width × height × bits per pixel ÷ 8` for bytes. Include palette, padding, headers, and compression only when the question specifies them. Doubling both dimensions gives four times the pixels. Increasing bit depth changes the number of bits at each pixel.

![Lossless reconstruction and lossy approximation are contrasted, with an RLE example.](../media/unit-14/lossless-lossy-and-rle.png "Check whether decoding recovers every original value in each example.")

![A row-major raster illustrates the relation between pixel count, bit depth, and raw size.](../media/unit-14/raster-bit-depth-and-size.png "Identify values stored per pixel before converting the total bits to bytes.")

### 2. Image formats, vector paths, and pages

- `GIF` indexes a palette of up to `256` colors per table and uses lossless `LZW` to preserve those indices. Reducing the source to a palette may discard colors before the LZW stage. GIF89a can store timed image sequences. `PNG` preserves stored samples losslessly, supports grayscale, indexed and truecolor data, and can include opacity through an alpha channel. Animated PNG uses APNG. At `16` bits per channel, RGB uses `48` bits per pixel and RGBA uses `64`.
- Common baseline `JPEG` uses a transform and lossy quantization. Coarse quantization can add blocking or ringing while keeping the pixel dimensions. BMP, TIFF, WebP, and HEIC are raster formats or image containers. Inspect the encoding and feature support for the task.
- A vector object stores geometry and style, such as a line's endpoints and stroke, a circle's center and radius, or a path's segments and control points. `SVG` can include both vector objects and embedded images. At a new size, a renderer samples a vector path from the geometry. Enlarging a coarse raster expands or interpolates its existing pixels. A pen plotter converts the geometry into commands that move a physical pen along the path. Rendered 3D animation produces raster frames for display.
- A page description can position text, paths, and raster images. A PDF page can combine these objects. In `PostScript`, an interpreter executes drawing commands, such as move, draw, stroke, place scalable text, and finish the page. PostScript has ASCII syntax and can include binary data. HTML and XHTML describe document structure, CSS describes presentation, and XML is a markup syntax used by formats such as SVG.

![GIF, PNG, and JPEG examples compare representation, typical use, and lossless or lossy coding.](../media/unit-14/gif-png-jpeg-formats.png "Use the stored image properties and required fidelity to explain the format choice.")

![A raster pixel grid and vector paths illustrate the effects of resizing and drawing from geometry.](../media/unit-14/raster-versus-vector.png "Explain how each representation produces the enlarged image.")

![A page-description example positions text, paths, and raster content alongside a markup example.](../media/unit-14/page-descriptions-and-markup.png "Separate the document's structure from the commands or rules that govern its presentation.")

### 3. Video, codecs, and delivery

- Raw RGB video is a timed sequence of rasters. Multiply `bytes per frame × frames/s × duration`. A video encoder can exploit patterns within frames and predictable changes between frames. A decoder reconstructs frames from the coded stream.
- A `codec` defines how a media stream is encoded and decoded. A `container` such as MP4 or AVI organizes streams, timing, and metadata. An MP4 can hold H.264 video and a separate audio stream. Decoder support matters at both levels.
- Identify `H.262` as MPEG-2 Video, `H.264/AVC` as MPEG-4 Part 10, and `H.265/HEVC` as High Efficiency Video Coding. MPEG-4 Part 2 is a separate coding standard from Part 10. Compare coding choices using quality at the stated bit rate, encoding cost, and decoder support.
- For compressed payload size, add average stream rates in the same units, multiply by duration, and divide by eight. A streaming player receives, buffers, decodes, and presents according to timestamps. If sustained delivery falls below consumption, its buffer can empty. An adaptive player can select a lower-bitrate rendition.

![Video codecs encode streams and containers organize streams for storage or delivery.](../media/unit-14/video-codecs-containers-and-delivery.png "Name which part encodes picture data and which part packages the streams.")

### 4. Sampling, quantization, and audio formats

- An ADC `samples` an analog waveform at chosen instants and `quantizes` each amplitude to a representable level. `PCM` encodes the chosen level. Sample rate controls time spacing, bit depth controls the number of amplitude codes, and channel count controls how many samples each frame holds.
- `44.1 kHz` is `44,100` samples/s per channel in the CD example, and `48 kHz` is common in video production. For ideal band-limited sampling, the input frequencies must stay below half the sample rate. An anti-aliasing filter limits the bandwidth. With fixed-width PCM, `payload bytes = sample rate × bits per sample per channel × channels × seconds ÷ 8`.
- A `WAV` container often holds PCM and can hold other audio formats. `FLAC` preserves waveform samples losslessly. `MP3` is lossy and can use psychoacoustic masking to represent less audible detail with lower precision. `MIDI` stores note, timing, and controller events and relies on a synthesizer for playback. Stereo can capture distinct left and right waveforms.

![Sampling rate, bit depth, channel count, and PCM quantities are labeled on an audio signal example.](../media/unit-14/sampling-quantization-and-pcm.png "Match time, amplitude resolution, and channel count to the quantities in the size calculation.")

![WAV, FLAC, MP3, and MIDI illustrate different storage and playback representations.](../media/unit-14/audio-formats-and-midi.png "Determine whether each format example stores audio data or musical events.")

## Class Example

### Encode a small image or repeated data

- The `16` bytes `AAABBBBBCCDDDDDD` become `(3,A) (5,B) (2,C) (6,D)`. The four two-byte pairs use `8` bytes. Under the same scheme, `ABAB` has four runs and grows from `4` to `8` bytes.
- In the `4 × 4` grayscale grid, zero-based row `2`, column `3` holds `1011`, level `11`. The grid uses `16 × 4 = 64` bits. In the direct RGB example, `(32, 160, 224)` stores the bytes `20 A0 E0` in RGB order. A `640 × 480` image at `24` bits per pixel uses `921,600 B = 900 KiB` before headers or compression. Doubling both dimensions gives `3,686,400 B`.

![Runs in AAABBBBBCCDDDDDD are encoded as counts and symbols and then reconstructed.](../media/unit-14/rle-encode-and-decode.gif "Verify the count for every run and decode to check exact recovery of the input.")

![A 640 by 480 raster example counts pixels, bits, and bytes before and after doubling the dimensions.](../media/unit-14/raster-pixels-to-bytes.gif "Multiply the two dimensions before applying bit depth to compare storage requirements.")

### Estimate a video payload

- Ten seconds of `1,920 × 1,080`, 24-bit RGB at `30 frames/s` gives `300` frames at `6,220,800 B` each, for `1,866,240,000 B` of raw video. For a coded example at `8 Mb/s` video plus `192 kb/s` audio, ten seconds gives `10,240,000 B` of stream payload before container and transport overhead.

![A raw video estimate uses resolution, color depth, frame rate, and duration, then compares a compressed stream.](../media/unit-14/raw-and-compressed-video-payload.gif "Apply raw and encoded rate assumptions to the appropriate calculation.")

### Quantize and size a recording

- In the teaching model, sample every `1 ms` (`1,000 samples/s`). The 3-bit quantizer chooses the nearest of eight levels from `−1.00 V` to `0.75 V` in `0.25 V` steps. At `0, 1, 2, 5 ms`, the measured values `0.000, 0.495, 0.700, −0.495 V` map to `0.00, 0.50, 0.75, −0.50 V`, with codes `100, 110, 111, 010`. At `2 ms`, stored minus measured is `+0.05 V`.
- At `44,100 samples/s` per channel, `16 bits` per sample, and two channels, PCM uses `1,411,200 bits/s`. Ten seconds uses `1,764,000 B` of payload before metadata or compression.

![A waveform is sampled at fixed times and mapped onto a three-bit quantization grid.](../media/unit-14/sample-then-quantize.gif "Distinguish choosing a sample time from choosing a representable amplitude.")

![A 16-bit stereo PCM example multiplies sample rate, duration, channels, and bytes per sample.](../media/unit-14/pcm-recording-size.gif "Count samples for each channel before combining the channels into a total byte count.")

## Common Mistakes

### Count what the format actually stores

- State whether a question asks for raw samples, coded payload, or full file size. Keep bits and bytes separate. Scale width and height independently and include channel count only where the representation requires it.
- Identify the codec from the stream information and the container from its structure. Review the palette step and the lossless GIF coding step separately. Inspect SVG and PDF for embedded raster images before predicting scaling or file size.

![A checklist distinguishes what is stored from how a signal has been sampled, compressed, or represented.](../media/unit-14/nontext-counting-and-naming.png "Choose the counting unit after identifying the representation.")

### Name the change in the signal

- Use sample rate for when measurements are taken and bit depth for the available amplitude levels. When estimating audio size, use samples per second per channel. Choose PCM or lossless coding for an exact waveform archive and MIDI for performance instructions.
