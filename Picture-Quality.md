# Picture quality: vendor vs open stack

Per SoC/sensor comparison of the Ingenic vendor stack (vendor `tx-isp` + libimp) and the open stack (open-tx-isp + OpenIMP) on the same camera, same position and light, plus an encoder test pattern (synthetic NV12 pattern fed into the encoders, decoded and compared with the ideal). Only synthetic test patterns are shown as pictures; scene results are given as numbers.

| SoC | Sensor | Page |
|---|---|---|
| T20 | JX-F23 | [T20 / JX-F23](Picture-Quality-T20-jxf23) |
| T21 | JX-F23 | [T21 / JX-F23](Picture-Quality-T21-jxf23) |
| T23 | SC2336P | [T23 / SC2336P](Picture-Quality-T23-sc2336p) |
| T31 | SC4336P | [T31 / SC4336P](Picture-Quality-T31-sc4336p) |

T40/T41: encoder test pattern passed (H.264 chroma bit-exact, SSIM ≥ 0.997, incl. I2D rotation); vendor comparison pending.
