This page shows the current implementation status of the [WebGPU API spec](https://gpuweb.github.io/gpuweb/) in browsers. It also lists some resources (samples, demos) for enthusiastic web developers. Also note the [WebGPU Shading Language spec](https://gpuweb.github.io/gpuweb/wgsl/) that's hosted separately.

The [public-gpu@w3.org](https://lists.w3.org/Archives/Public/public-gpu/) mailing list is a good place to ask questions or provide feedback on the API.

You can also join the chat on Matrix in the "Web Graphics" Matrix Community: [#webgraphics:matrix.org](https://matrix.to/#/#webgraphics:matrix.org). The general WebGPU channel is [#WebGPU:matrix.org](https://matrix.to/#/#WebGPU:matrix.org).

# Implementation Status

## Chromium (Chrome, Edge, etc.)

WebGPU has begun shipping to Mac/Windows/ChromeOS in **Chrome 113 and Edge 113!**
As always, developers should develop against
[Chrome Canary](http://chrome.com/canary) or
[Edge Canary](https://www.microsoftedgeinsider.com/en-us/download).
Increased reach, other platforms, and bug fixes are ongoing.<sup>1</sup>

| Android  | Chrome OS | Linux | Mac | Windows x86/x64 | Windows ARM64 |
| :------: | :-------: | :---: | :-: | :-----: | :-: |
| 121 | 113 | 👷 Behind a flag <sup>2 3</sup> | 113 | 113 | 👷 Behind a flag <sup>2</sup> |

- <sup>1</sup> For details, look at the [WebGPU-related components](https://issues.chromium.org/savedsearches/6760928) in the Chromium/Dawn/Tint issue tracker:
    Search these before [filing new bugs](https://issues.chromium.org/issues/new?noWizard=true&component=1456980).
- <sup>2</sup> The `chrome://flags/#enable-unsafe-webgpu` flag must be enabled (not `enable-webgpu-developer-features`).
- <sup>3</sup> Linux experimental support also requires launching the browser with
  `--ozone-platform=x11 --enable-features=Vulkan,VulkanFromANGLE,DefaultANGLEVulkan`
  (If this doesn't work, first make sure your graphics drivers are up-to-date!
  Comment on [#5022](https://github.com/gpuweb/gpuweb/issues/5022) if things still don't work so we can check if your system needs more flags.)

## Firefox and Servo

These browser implementations are based on the [WGPU](https://github.com/gfx-rs/wgpu) project.

### Firefox

WebGPU was enabled on Windows in Firefox 141, which was released on 2025-7-22. The Mozilla graphics team published a [blog post][fx141] about it.

[fx141]: https://mozillagfx.wordpress.com/2025/07/15/shipping-webgpu-on-windows-in-firefox-141/

Mozilla expects to ship on Mac and Linux in the coming months, with Android coming later.

WebGPU is [enabled by default](https://developer.mozilla.org/en-US/docs/Mozilla/Firefox/Experimental_features#webgpu_api) in [Nightly](https://nightly.mozilla.org/) Firefox builds on Windows, Linux, and Mac, but not on Android.

All the issues and feature requests are tracked by the [Graphics: WebGPU](https://bugzilla.mozilla.org/buglist.cgi?product=Core&component=Graphics%3A%20WebGPU) component in Bugzilla.

### Servo

Work [in progress](https://github.com/servo/servo/projects/24), enabled by "dom.webgpu.enabled" pref.

## Safari

In macOS Tahoe 26, iOS 26, iPadOS 26, and visionOS 26, WebGPU is supported and enabled by default.

Please file any bugs, suggestions, or missing optional feature requests to https://bugs.webkit.org/enter_bug.cgi?product=WebKit&component=WebGPU

Safari Technology Preview, https://developer.apple.com/safari/technology-preview/, on macOS 26 can be used to verify the latest features and bug fixes to Safari's WebGPU implementation.

# Materials

## Samples

* [webgpu-samples](https://austineng.github.io/webgpu-samples/) for Chrome and Firefox (uses WGSL, or GLSL via SPIR-V)
* [wgpu-rs samples](https://wgpu.rs) for Firefox and Chrome (uses GLSL via SPIR-V), compiled from [Rust](https://github.com/gfx-rs/wgpu-rs)
* [WebKit/Safari Demos](https://webkit.org/demos/webgpu) See above samples

## Demos

* [webgpu-clustered-shading](https://github.com/toji/webgpu-clustered-shading)
* [Meta-balls](https://toji.github.io/webgpu-metaballs/)
* [Spookyball](https://spookyball.com/) - 3D version of "Breakout", Halloween theme.
* [WebGPU Playground](https://webgpu-playground.netlify.app/) - a student project at Imperial College London. [feedback](https://forms.office.com/pages/responsepage.aspx?id=B3WJK4zudUWDC0-CZ8PTB-fvlzml-hFEprxqLaQ4CghUNUlDRzlRUFYwTVdBWlVVN1AzQzk2NjhNMS4u)
* [three.js WebGPURenderer](https://threejs.org/examples/?q=webgpu)

## Articles

* [Get started with GPU Compute on the Web](https://developers.google.com/web/updates/2019/08/get-started-with-gpu-compute-on-the-web)
* [WebGPUFundamentals](https://webgpufundamentals.org)

## Frameworks

* [Babylon.js](https://www.babylonjs.com/) (uses SPIR-V)
  * [WebGPU documentation](https://doc.babylonjs.com/extensions/webgpu)
  * Performance comparison demo of [WebGL Forest](https://www.babylonjs.com/Demos/WebGPU/forestWebGL.html) vs [WebGPU Forest](https://www.babylonjs.com/Demos/WebGPU/forestWebGPU.html) (uses SPIR-V)