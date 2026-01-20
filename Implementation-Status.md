# Implementation Status

**🌐🌐 For general WebGPU information and resources, visit [webgpu.org](https://webgpu.org). 🌐🌐**

**👷👷 Developers are highly recommended to test regularly against pre-release versions in order to catch issues before they reach users! 👷👷**
<br>
[Chrome Canary](http://chrome.com/canary) - [Edge Canary](https://www.microsoftedgeinsider.com/en-us/download) - [Firefox Nightly](https://www.firefox.com/en-US/channel/desktop/) - [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/)

### Reporting Implementation Issues (bugs, implementation requests, etc.)

1. Test in the latest pre-release browser version to see if the issue is still present.
1. Search to see if you can find an issue already filed, then file a bug.
    - Chromium/Dawn: [Search bugs][bugs-cr], [File a new bug][bug-cr]
    - Firefox: [Search/file Firefox bugs][bug-fx], [Search wgpu bugs][bugs-wgpu]
    - Safari: [Search WebKit bugs][bugs-wk], [File a new bug][bug-wk]

[bugs-cr]: https://issues.chromium.org/savedsearches/6760928
[bug-cr]: https://issues.chromium.org/issues/new?noWizard=true&component=1456980
[bug-fx]: https://bugzilla.mozilla.org/enter_bug.cgi?format=guided&product=Core&component=Graphics%3A+WebGPU
[bugs-wgpu]: https://github.com/gfx-rs/wgpu/issues
[bugs-wk]: https://bugs.webkit.org/buglist.cgi?component=WebGPU&list_id=12728327&product=WebKit&resolution=---
[bug-wk]: https://bugs.webkit.org/enter_bug.cgi?product=WebKit&component=WebGPU

## Chromium (Chrome, Edge, etc.)

| Mac, Windows (x86/x64), ChromeOS | Android | Linux | Windows (ARM64) |
|:---|:---|:---|:---|
| ✅ [113][cr113] | ✅ ARM/Qualcomm/Intel: [121][cr121] & Android 12+<br><br>✅ Imagination: [139][cr-imgtec] & Android 16+<br><br>👷 Others: TBD | 🔜 Intel Gen12+: [144 Beta (Stable 2025-01-13)][cr144]<br><br><details><summary>👷 Others: Behind a flag</summary> Requires launching the browser from the command line with:<br><code>--enable-unsafe-webgpu --ozone-platform=x11 --use-angle=vulkan --enable-features=Vulkan,VulkanFromANGLE</code><br>(Make sure your graphics drivers are up-to-date! If it still doesn't work, comment on <a href="https://github.com/gpuweb/gpuweb/issues/5022">#5022</a>.)</details> | <details><summary>👷 Behind a flag</summary> Requires <code>chrome://flags/#enable-unsafe-webgpu</code> or the <code>--enable-unsafe-webgpu</code> command line flag.</details> |

[cr113]: https://developer.chrome.com/blog/new-in-webgpu-113
[cr121]: https://developer.chrome.com/blog/new-in-webgpu-121
[cr-imgtec]: https://chromiumdash.appspot.com/commit/472e65391d0736097e9aa13f0cce7849876abe2a
[cr144]: https://crbug.com/442791440

<!-- TODO: update cr144 to point to blog when available -->

Implementation based on the [Dawn](https://github.com/google/dawn) C++ project.

## Firefox

| Windows | Mac (macOS 26+, Apple Silicon) | Mac (other) | Linux | Android |
|:---|:---|:---|:---|:---|
| ✅ [141][fx141] ([blog post][fx141blog]) | ✅ [145][fx145] | 👷 Nightly <sup>1</sup> | 👷 Nightly <sup>1</sup> | 👷 Behind a flag <sup>2</sup> |

- <sup>1</sup> Enabled by default in Nightly, but not Stable/Beta. Mozilla expects to ship on Linux, in 2026. Additional Mac platforms are TBD.
- <sup>2</sup> Disabled by default. Use Firefox Beta or Nightly and set the `about:config` setting `gfx.webgpu.ignore-blocklist` to enable. Mozilla expects to do work on Android in 2026.

[fx141]: https://www.firefox.com/en-US/firefox/141.0/releasenotes/
[fx141blog]: https://mozillagfx.wordpress.com/2025/07/15/shipping-webgpu-on-windows-in-firefox-141/
[fx145]: https://www.firefox.com/en-US/firefox/145.0/releasenotes/

Implementation based on the [wgpu](https://github.com/gfx-rs/wgpu) Rust project.

## Safari

| macOS | iOS/iPadOS | visionOS |
|:---|:---|:---|
| ✅ 26 | ✅ 26 | ✅ 26 |

In macOS Tahoe 26, iOS 26, iPadOS 26, and visionOS 26, WebGPU is supported and enabled by default.

## Servo

Work [in progress](https://github.com/servo/servo/projects/24), enabled by "dom.webgpu.enabled" pref.

Implementation based on the [wgpu](https://github.com/gfx-rs/wgpu) Rust project.

---

# Materials

<!-- TODO: https://github.com/webgpu/webgpu.org/issues/2 - move all of these links to webgpu.org and remove them from here -->

## Samples

* [webgpu-samples](https://austineng.github.io/webgpu-samples/) for Chrome and Firefox (uses WGSL, or GLSL via SPIR-V)
* [wgpu-rs samples](https://wgpu.rs) for Firefox and Chrome (uses GLSL via SPIR-V), compiled from [Rust](https://github.com/gfx-rs/wgpu-rs)
* [WebKit/Safari Demos](https://webkit.org/demos/webgpu) See above samples

## Demos

* [webgpu-clustered-shading](https://github.com/toji/webgpu-clustered-shading)
* [Meta-balls](https://toji.github.io/webgpu-metaballs/)
* [Spookyball](https://spookyball.com/) - 3D version of "Breakout", Halloween theme.
* [three.js WebGPURenderer](https://threejs.org/examples/?q=webgpu)

## Articles

* [Get started with GPU Compute on the Web](https://developers.google.com/web/updates/2019/08/get-started-with-gpu-compute-on-the-web)
* [WebGPUFundamentals](https://webgpufundamentals.org)

## Frameworks

* [Babylon.js](https://www.babylonjs.com/)
  * [WebGPU documentation](https://doc.babylonjs.com/extensions/webgpu)
  * Performance comparison demo of [WebGL Forest](https://www.babylonjs.com/Demos/WebGPU/forestWebGL.html) vs [WebGPU Forest](https://www.babylonjs.com/Demos/WebGPU/forestWebGPU.html)