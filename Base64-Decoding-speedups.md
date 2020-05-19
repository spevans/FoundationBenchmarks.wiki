Benchmarks for Pull requests for speeding up Base64 decoding in `Data` and `NSData`

Performed on an iMac 12,2 mid-2001 with quad Intel(R) Core(TM) i7-2600 CPU @ 3.40GHz running Ubuntu18.04 natively

* Base branch: DEVELOPMENT-SNAPSHOT-2020-05-11.
* PR for swift-decode1: https://github.com/apple/swift-corelibs-foundation/pull/2796

| Base64Tests.base64DecodeShortSpeed        | DEVELOPMENT-SNAPSHOT-2020-05-11 | swift-decode1 | difference |  pct  | swift-decode2 | difference |  pct  | swift-decode3 | difference |  pct  | First to Last |  pct  |
|-------------------------------------------|---------------------------------|---------------|------------|-------|---------------|------------|-------|---------------|------------|-------|---------------|-------|
| NSData-decodeString                       |                        23029 ms |       7261 ms |  -15768 ms |  -68% |       5388 ms |   -1873 ms |  -26% |       3335 ms |   -2053 ms |  -38% |     -19694 ms |  -86% |
| NSData-decodeString - Ignore Unknown      |                        23051 ms |       7248 ms |  -15803 ms |  -69% |       5362 ms |   -1886 ms |  -26% |       3357 ms |   -2005 ms |  -37% |     -19694 ms |  -85% |
| NSData-decodeData                         |                        30539 ms |      28856 ms |   -1683 ms |   -6% |      26196 ms |   -2660 ms |   -9% |       3387 ms |  -22809 ms |  -87% |     -27152 ms |  -89% |
| NSData-decodeData - Ignore Unknown        |                        30715 ms |      29376 ms |   -1339 ms |   -4% |      26188 ms |   -3188 ms |  -11% |       3368 ms |  -22820 ms |  -87% |     -27347 ms |  -89% |
| Data-decodeString                         |                        23679 ms |       8340 ms |  -15339 ms |  -65% |       5957 ms |   -2383 ms |  -29% |       3886 ms |   -2071 ms |  -35% |     -19793 ms |  -84% |
| Data-decodeString - Ignore Unknown        |                        23679 ms |       7858 ms |  -15821 ms |  -67% |       5948 ms |   -1910 ms |  -24% |       3896 ms |   -2052 ms |  -34% |     -19783 ms |  -84% |
| Data-decodeData                           |                        31756 ms |      29249 ms |   -2507 ms |   -8% |      26772 ms |   -2477 ms |   -8% |       3950 ms |  -22822 ms |  -85% |     -27806 ms |  -88% |
| Data-decodeData - Ignore Unknown          |                        31275 ms |      29149 ms |   -2126 ms |   -7% |      26729 ms |   -2420 ms |   -8% |       3926 ms |  -22803 ms |  -85% |     -27349 ms |  -87% |
| Base64kit                                 |                         3233 ms |       3139 ms |     -94 ms |   -3% |       3105 ms |     -34 ms |   -1% |       3131 ms |      26 ms |   +1% |       -102 ms |   -3% |

| Base64Tests.base64DecodeLongSpeed         | DEVELOPMENT-SNAPSHOT-2020-05-11 | swift-decode1 | difference |  pct  | swift-decode2 | difference |  pct  | swift-decode3 | difference |  pct  | First to Last |  pct  |
|-------------------------------------------|---------------------------------|---------------|------------|-------|---------------|------------|-------|---------------|------------|-------|---------------|-------|
| NSData-decodeString                       |                        56122 ms |      14177 ms |  -41945 ms |  -75% |      10408 ms |   -3769 ms |  -27% |       5977 ms |   -4431 ms |  -43% |     -50145 ms |  -89% |
| NSData-decodeString - Ignore Unknown      |                        56074 ms |      14307 ms |  -41767 ms |  -74% |      10409 ms |   -3898 ms |  -27% |       5974 ms |   -4435 ms |  -43% |     -50100 ms |  -89% |
| NSData-decodeData                         |                        56291 ms |      59054 ms |    2763 ms |   +5% |      54499 ms |   -4555 ms |   -8% |       5977 ms |  -48522 ms |  -89% |     -50314 ms |  -89% |
| NSData-decodeData - Ignore Unknown        |                        56274 ms |      58911 ms |    2637 ms |   +5% |      54692 ms |   -4219 ms |   -7% |       5980 ms |  -48712 ms |  -89% |     -50294 ms |  -89% |
| Data-decodeString                         |                        56375 ms |      14383 ms |  -41992 ms |  -74% |      10629 ms |   -3754 ms |  -26% |       6175 ms |   -4454 ms |  -42% |     -50200 ms |  -89% |
| Data-decodeString - Ignore Unknown        |                        56312 ms |      14457 ms |  -41855 ms |  -74% |      10798 ms |   -3659 ms |  -25% |       6188 ms |   -4610 ms |  -43% |     -50124 ms |  -89% |
| Data-decodeData                           |                        56418 ms |      59103 ms |    2685 ms |   +5% |      54539 ms |   -4564 ms |   -8% |       6226 ms |  -48313 ms |  -89% |     -50192 ms |  -89% |
| Data-decodeData - Ignore Unknown          |                        56439 ms |      59037 ms |    2598 ms |   +5% |      54601 ms |   -4436 ms |   -8% |       6191 ms |  -48410 ms |  -89% |     -50248 ms |  -89% |
| Base64kit                                 |                         6302 ms |       6035 ms |    -267 ms |   -4% |       6523 ms |     488 ms |   +8% |       6033 ms |    -490 ms |   -8% |       -269 ms |   -4% |
