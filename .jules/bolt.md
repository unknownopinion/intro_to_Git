## 2026-04-04 - Optimize Static Asset Compression
**Learning:** Large unoptimized PNGs significantly increase overall binary size and potential payload sizes (load times). In static documentation assets, they can be compressed losslessly.
**Action:** Use `optipng -o7` to optimize static image assets losslessly.
