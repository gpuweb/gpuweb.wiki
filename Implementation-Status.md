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
| ✅ [113][cr113] | ✅ ARM/Qualcomm/Intel, Android 12+: [121][cr121]<br><br>✅ Imagination, Android 16+: [139][cr-imgtec]<br><br>👷 Samsung Xclipse, Android 12+: [tentatively 153](https://chromiumdash.appspot.com/commit/135b255508d590a69d29e86f6b47338a6572de80)<br><br>👷 Others: TBD | ✅ Intel Gen12+: [144][cr144]<br><br>✅ NVIDIA (driver 535.183.01+) Wayland: [147][cr147-148]<br><br><details><summary>👷 Others: Behind a flag</summary> Requires launching the browser from the command line with:<br><code>--enable-unsafe-webgpu --ozone-platform=x11 --use-angle=vulkan --enable-features=Vulkan,VulkanFromANGLE</code><br>(Make sure your graphics drivers are up-to-date! If it still doesn't work, comment on <a href="https://github.com/gpuweb/gpuweb/issues/5022">#5022</a>.)</details> | <details><summary>👷 Behind a flag</summary> Requires <code>chrome://flags/#enable-unsafe-webgpu</code> or the <code>--enable-unsafe-webgpu</code> command line flag.</details> |

[cr113]: https://developer.chrome.com/blog/new-in-webgpu-113
[cr121]: https://developer.chrome.com/blog/new-in-webgpu-121
[cr-imgtec]: https://chromiumdash.appspot.com/commit/472e65391d0736097e9aa13f0cce7849876abe2a
[cr144]: https://developer.chrome.com/blog/new-in-webgpu-144
[cr147-148]: https://developer.chrome.com/blog/new-in-webgpu-147-148

Implementation based on the [Dawn](https://github.com/google/dawn) C++ project.

## Firefox

| Windows | Mac (Apple Silicon) | Mac (other) | Linux | Android |
|:---|:---|:---|:---|:---|
| ✅ [141][fx141] ([blog post][fx141blog]) | ✅ [145][fx145] on macOS 26+<br>✅ [147][fx147] on all macOS versions | 👷 Nightly <sup>1</sup> | 👷 Nightly <sup>1</sup> | 👷 Behind a flag <sup>2</sup> |

- <sup>1</sup> Enabled by default in Nightly, but not Stable/Beta. Mozilla expects to ship on Linux in 2026. Additional Mac platforms are TBD.
- <sup>2</sup> Disabled by default. Use Firefox Beta or Nightly and set the `about:config` setting `gfx.webgpu.ignore-blocklist` to enable. Mozilla expects to do work on Android in 2026.

[fx141]: https://www.firefox.com/en-US/firefox/141.0/releasenotes/
[fx141blog]: https://mozillagfx.wordpress.com/2025/07/15/shipping-webgpu-on-windows-in-firefox-141/
[fx145]: https://www.firefox.com/en-US/firefox/145.0/releasenotes/
[fx147]: https://www.firefox.com/en-US/firefox/147.0/releasenotes/

Implementation based on the [wgpu](https://github.com/gfx-rs/wgpu) Rust project.

## Safari

| macOS | iOS/iPadOS | visionOS |
|:---|:---|:---|
| ✅ 26 | ✅ 26 | ✅ 26 |

In macOS Tahoe 26, iOS 26, iPadOS 26, and visionOS 26, WebGPU is supported and enabled by default.

## Servo

Work [in progress](https://github.com/servo/servo/projects/24), enabled by "dom.webgpu.enabled" pref.

Implementation based on the [wgpu](https://github.com/gfx-rs/wgpu) Rust project.