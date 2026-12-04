# BurnRagdoll XPBD documentation

- [English user guide](https://sweetmaxburn.github.io/burnragdoll-docs/)
- [中文使用教程](https://sweetmaxburn.github.io/burnragdoll-docs/zh.html)

Complete bilingual documentation for BurnRagdoll XPBD function version 0.9.4.51: 34 chapters per language, parameter explanations, operating steps, troubleshooting, 24 measured GIF demonstrations per language and 27 Blender practice scenes. The Word handbook is Chinese.

The website is static HTML and can also be opened locally. Keep media/, media/en/, examples/ and the Word file in their relative locations. English starts at index.html; Chinese starts at zh.html. GIFs show measured simulation in a fixed teaching view; actual interface screenshots are labeled separately.

Examples were verified on Windows x64 with Blender 5.3.0. The guide explains pure-Python performance, concave-collision and older-edition compatibility limits. The contained GPL license and third-party notices accompany the documentation and example distribution.

## Updating

Replace the documentation snapshot while preserving its directory structure, then commit to main. GitHub Pages publishes the main branch root. The .nojekyll marker keeps the prebuilt HTML unchanged.
