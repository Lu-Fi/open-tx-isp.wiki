# T21 / JX-F23: vendor vs open stack (2026-10-19)

## Setup
- SoC T21N, sensor SOI JX-F23, kernel 3.10.14, uClibc. Two identical cameras side by side, mounts differ slightly
  (field of view not identical), captured at the same second.
- **Open:** open-tx-isp 56229bf4 + OpenIMP 26dbdebe, a streamer (OpenIMP flavour).
- **Vendor:** flashed vendor build: Ingenic `tx-isp-t21.ko isp_clk=100000000` + libimp 1.0.33, the streamer built with `USE_OPENIMP=0`.
- Indoor, dark, IR, both in night mode. Sensor test pattern: not found (no register in the SDK driver, no datasheet locally).

## Results (scene, numbers only; different framing, so only indicative)

| Metric | vendor JPEG | open JPEG | vendor H.264 | open H.264 |
|---|---|---|---|---|
| mean Y | 98.9 | 105.1 | 98.5 | 104.1 |
| Y p1..p99 | 38..255 | 23..255 | 38..255 | 23..255 |
| sharpness (Laplacian variance) | 394 | 565 | 377 | 556 |
| noise (flat blocks) | 0.46 | 0.63 | 0.78 | 0.43 |

Format markers: vendor JPEG without JFIF APP0, open JPEG with JFIF; both full range/BT.601. H.264: no video_signal_type in either.

## Assessment
- Night mode: open slightly brighter with deeper blacks and more detail; noise comparable. Framing differs, so no strong conclusion.

## Open points
- Same-camera A/B (vendor ko at runtime on the open twin) would remove the framing difference.

## Encoder test pattern (open stack, synthetic source)

The frame source hands a synthetic NV12 pattern (grey ramps, 32 px checkerboard 16/235, eight colour bars) to the encoders (OpenIMP `OPENIMP_TEST_PATTERN=1`, test hook, off by default). The stream is decoded on the host and compared with the ideal picture. The vendor libimp has no frame injection, so only the open side is measured. ![T21-jxf23-encoder-pattern.png](images/picture-quality/T21-jxf23-encoder-pattern.png).

| Stream | PSNR Y | PSNR U/V | SSIM Y | bar colour error | checker 16/235 |
|---|---|---|---|---|---|
| H.264 1920x1080 | 52.5 | 75.5/73.7 | 0.9960 | 0 | 16.2/235.0 |
| H.264 640x360 | 51.5 | 70.7/68.9 | 0.9949 | 0 | 16.2/234.9 |
| H.264 320x240 | 51.3 | 99/72.9 | 0.9944 | 0 | 16.1/234.9 |
| JPEG 640x360 | 55.4 | 53.1/52.0 | 0.9979 | -1 at U/V 16/34 | exact |
| JPEG 320x240 | 53.5 | 48.7/48.3 | 0.9967 | -1 same | exact |

Sensor test pattern: no register found (see Open points); the SDK driver (jxf23.c) has none, no datasheet is available locally.

