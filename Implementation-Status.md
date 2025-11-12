# Implementation Status

This page shows the current implementation status of WebGPU in browsers.

**🌐🌐 For general WebGPU information and resources, visit [webgpu.org](https://webgpu.org). 🌐🌐**

**👷👷 Developers are highly recommended to test regularly against pre-release versions in order to catch issues before they reach users! 👷👷**
<br>
[Chrome Canary](http://chrome.com/canary) - [Edge Canary](https://www.microsoftedgeinsider.com/en-us/download) - [Firefox Nightly](https://www.firefox.com/en-US/channel/desktop/) - [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/)

## Chromium (Chrome, Edge, etc.) - based on [Dawn](https://github.com/google/dawn)

| Mac, Windows (x86/x64), ChromeOS | Android | Linux | Windows (ARM64) |
|:---|:---|:---|:---|
| ✅ [113][cr113] | ✅ [121][cr121] | 👷 Behind a flag <sup>1</sup> | 👷 Behind a flag <sup>2</sup> |

- <sup>1</sup> Linux requires launching the browser from the command line with:<br>
  `--enable-unsafe-webgpu --ozone-platform=x11 --use-angle=vulkan --enable-features=Vulkan,VulkanFromANGLE`<br>
  (Make sure your graphics drivers are up-to-date! If it still doesn't work, comment on [#5022](https://github.com/gpuweb/gpuweb/issues/5022).)
- <sup>2</sup> Windows ARM64 requires `chrome://flags/#enable-unsafe-webgpu` or the `--enable-unsafe-webgpu` command line flag.

[cr113]: https://developer.chrome.com/blog/new-in-webgpu-113
[cr121]: https://developer.chrome.com/blog/new-in-webgpu-121

### Reporting Bugs

- Verify the issue is still present in [Chrome Canary](http://chrome.com/canary) or [Edge Canary](https://www.microsoftedgeinsider.com/en-us/download).
- Search for bugs in the [WebGPU-related components in the Chromium/Dawn/Tint issue tracker](https://issues.chromium.org/savedsearches/6760928).
- File new bugs [here](https://issues.chromium.org/issues/new?noWizard=true&component=1456980).

## Firefox - based on [wgpu](https://github.com/gfx-rs/wgpu)

| Windows | Mac (Apple Silicon) | Mac (x64) | Linux | Android |
|:---|:---|:---|:---|:---|
| ✅ [141][fx141] ([blog post][fx141blog]) | ✅ [145][fx145] on macOS 26+ | 👷 Nightly <sup>1</sup> | 👷 Nightly <sup>1</sup> | 👷 Work in progress <sup>1</sup> |

- <sup>1</sup> Mozilla expects to ship on Mac and Linux in the coming months, with Android coming later.

  WebGPU is [enabled by default](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Experimental_features#webgpu_api) in [Nightly](https://nightly.mozilla.org/) Firefox builds on Linux and Mac, but not on Android.

[fx141]: https://www.firefox.com/en-US/firefox/141.0/releasenotes/
[fx141blog]: https://mozillagfx.wordpress.com/2025/07/15/shipping-webgpu-on-windows-in-firefox-141/
[fx145]: https://www.firefox.com/en-US/firefox/145.0/releasenotes/

### Reporting Bugs

- Verify the issue is still present in [Firefox Nightly](https://www.firefox.com/en-US/channel/desktop/).
- Search for bugs in the [Graphics: WebGPU](https://bugzilla.mozilla.org/buglist.cgi?product=Core&component=Graphics%3A%20WebGPU) component in Bugzilla and [in the wgpu project](https://github.com/gfx-rs/wgpu/issues).
- File bugs in Bugzilla.

## Safari

| macOS | iOS/iPadOS | visionOS |
|:---|:---|:---|
| ✅ 26 | ✅ 26 | ✅ 26 |

In macOS Tahoe 26, iOS 26, iPadOS 26, and visionOS 26, WebGPU is supported and enabled by default.

### Reporting Bugs

- Verify the issue is still present in [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/).
- Search for bugs in the [WebGPU](https://bugs.webkit.org/enter_bug.cgi?product=WebKit&component=WebGPU) component in WebKit.
- Please file any bugs, suggestions, or missing optional feature requests, above.

## Servo - based on [wgpu](https://github.com/gfx-rs/wgpu)

Work [in progress](https://github.com/servo/servo/projects/24), enabled by "dom.webgpu.enabled" pref.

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