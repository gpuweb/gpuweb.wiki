# Implementation Status

This page shows the current implementation status of WebGPU in browsers.

**🌐🌐 For general WebGPU information and resources, visit [webgpu.org](https://webgpu.org). 🌐🌐**

**👷👷 Developers are highly recommended to test regularly against pre-release versions in order to catch issues before they reach users! 👷👷**
<br>
[Chrome Canary](http://chrome.com/canary) - [Edge Canary](https://www.microsoftedgeinsider.com/en-us/download) - [Firefox Nightly](https://www.firefox.com/en-US/channel/desktop/) - [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/)

## Chromium (Chrome, Edge, etc.)

| Mac | Windows x86/x64 | ChromeOS | Android | Linux | Windows ARM64 |
|---|---|---|---|---|---|
| ✅ 113 | ✅ 113 | ✅ 113 | ✅ 121 | 👷 Behind a flag <sup>1</sup> | 👷 Behind a flag <sup>2</sup> |

- <sup>1</sup> Linux requires launching the browser from the command line with:<br>
  `--enable-unsafe-webgpu --ozone-platform=x11 --use-angle=vulkan --enable-features=Vulkan,VulkanFromANGLE`<br>
  (Make sure your graphics drivers are up-to-date! If it still doesn't work, comment on [#5022](https://github.com/gpuweb/gpuweb/issues/5022).)
- <sup>2</sup> Windows ARM64 requires `chrome://flags/#enable-unsafe-webgpu` or the `--enable-unsafe-webgpu` command line flag.

Chromium's implementation is based on the [Dawn](https://github.com/google/dawn) project.

### Reporting Bugs

- Verify the issue is still present in [Chrome Canary](http://chrome.com/canary) or [Edge Canary](https://www.microsoftedgeinsider.com/en-us/download).
- Search for bugs in the [WebGPU-related components in the Chromium/Dawn/Tint issue tracker](https://issues.chromium.org/savedsearches/6760928).
- File new bugs [here](https://issues.chromium.org/issues/new?noWizard=true&component=1456980).

## Firefox

| Windows | Mac | Linux | Android |
|---|---|---|---|
| ✅ 141 | 👷 Nightly <sup>1</sup> | 👷 Nightly <sup>1</sup> | 👷 Work in progress <sup>1</sup> |

WebGPU was enabled on Windows in Firefox 141, which was released on 2025-7-22. The Mozilla graphics team published a [blog post][fx141] about it.

- <sup>1</sup> Mozilla expects to ship on Mac and Linux in the coming months, with Android coming later.

  WebGPU is [enabled by default](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Experimental_features#webgpu_api) in [Nightly](https://nightly.mozilla.org/) Firefox builds on Linux and Mac, but not on Android.

Firefox's implementation is based on the [wgpu](https://github.com/gfx-rs/wgpu) project.

[fx141]: https://mozillagfx.wordpress.com/2025/07/15/shipping-webgpu-on-windows-in-firefox-141/

### Reporting Bugs

- Verify the issue is still present in [Firefox Nightly](https://www.firefox.com/en-US/channel/desktop/).
- Search for bugs in the [Graphics: WebGPU](https://bugzilla.mozilla.org/buglist.cgi?product=Core&component=Graphics%3A%20WebGPU) component in Bugzilla and [in the wgpu project](https://github.com/gfx-rs/wgpu/issues).
- File bugs in Bugzilla.

## Safari

| macOS | iOS/iPadOS | visionOS |
|---|---|---|
| ✅ 26 | ✅ 26 | ✅ 26 |

In macOS Tahoe 26, iOS 26, iPadOS 26, and visionOS 26, WebGPU is supported and enabled by default.

### Reporting Bugs

- Verify the issue is still present in [Safari Technology Preview](https://developer.apple.com/safari/technology-preview/).
- Search for bugs in the [WebGPU](https://bugs.webkit.org/enter_bug.cgi?product=WebKit&component=WebGPU) component in WebKit.
- Please file any bugs, suggestions, or missing optional feature requests, above.

## Servo

Like Firefox, Servo's implementation is based on the [WGPU](https://github.com/gfx-rs/wgpu) project.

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