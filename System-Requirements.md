This is a reference for the current *known* minimum **OS and hardware** requirements of the *current* draft of the WebGPU specification. Supporting all such devices is **not a requirement**; individual browsers may have their own, higher requirements, or block driver versions that are known to be broken.

Older WebGPU specifications may have lower requirements - for example, we may raise minimum macOS version when evergreen browsers stop shipping new versions on older OS versions.

(Note, *native, non-web-exposed* WebGPU implementations aren't beholden any minimum requirements here, or to the standard. So they may support older or less capable devices with feature emulation or compatibility gaps compared to the official spec.)

---

By category of platforms, with links to the decisions.

- iOS/iPadOS
    - OS version [15+](https://github.com/gpuweb/gpuweb/issues/639#issuecomment-613071255)
        - WebKit only gets new features on new OS releases, so WebGPU won't be available on the Web on any older iOS.
    - ~[A9](https://github.com/gpuweb/gpuweb/pull/356)~ ~[A10](https://github.com/gpuweb/gpuweb/issues/1069#issuecomment-1664904244)~ [A11](https://github.com/gpuweb/gpuweb/issues/3838#issuecomment-1753201476) (Apple4)+
- Mac Apple Silicon: all (macOS 11.0, A12z+ (Apple5))
- Mac x86: [10.13+](https://github.com/gpuweb/gpuweb/pull/508#issuecomment-679325852)
    - MTLGPUFamilyMac1 (but some implementations will, at least initially, require MTLGPUFamilyMac2 for indirect command buffers) - note this family has been deprecated in favor of MTLGPUFamilyMac2 (whatever that means) starting with macOS 13.0
- D3D12: Windows 10 (first release (1507)?), [FL 11_1 or (FL 11_0 + resource binding tier 2)](https://github.com/gpuweb/gpuweb/issues/1069#issuecomment-963543832).
    <details><summary>(D3D12 FL11_0+ = SM5.1+)</summary>

    - [FL docs](https://docs.microsoft.com/en-us/windows/win32/direct3d11/overviews-direct3d-11-devices-downlevel-intro#feature-support-for-feature-levels-12_2-through-9_3)
    - Direct3D 11 only support SM5.0 or less.
    - Direct3D 12 only support SM4.0 or above.
    - SM5.1 and below are DXBC.
    - SM6.0 and above are DXIL.

    </details>
- Android/Linux: Vulkan 1.0+(?) with:
    - [`fragmentStoresAndAtomics`](https://github.com/gpuweb/gpuweb/issues/639#issuecomment-613094223)
    - [`fullDrawIndexUint32`](https://github.com/gpuweb/gpuweb/issues/1343#issuecomment-895559284)
    - [BC || (ETC2 && ASTC LDR 2D)](https://github.com/gpuweb/gpuweb/issues/144#issuecomment-865283672)
    - [`maxImageArrayLayers` &ge; 256](https://github.com/gpuweb/gpuweb/pull/2059)
    - Implicitly must have either `S8_UINT` or `D24_UNORM_S8_UINT` (which is true universally across AMD/NVIDIA/Intel/Android), though only because the spec says `stencil8` can be implemented as either `stencil8` or `depth24unorm-stencil8` and doesn't mention `depth32float-stencil8`.
    - Vulkan 1.1, or the following extensions:
      - ~[`VK_KHR_maintenance1` or `VK_AMD_negative_viewport_height`](https://github.com/gpuweb/gpuweb/issues/120)~
      - [`VK_KHR_maintenance1`](https://github.com/gpuweb/gpuweb/issues/4251#issuecomment-1656125294)
      - [`VK_KHR_maintenance2`](https://github.com/gpuweb/gpuweb/issues/3036)
    - [`maxVertexOutputComponents >= 68 && maxFragmentInputComponents >= 68`](https://github.com/gpuweb/gpuweb/issues/1962#issuecomment-1966619852)
- Vulkan mobile hardware
    - Adreno: [500+](https://github.com/gpuweb/gpuweb/issues/639#issuecomment-613094223)
    - Mali: ?
        - Haven't chosen a target, but see query results below for what should currently be supported (looks like most Mali-G51+ devices)
    - PowerVR: ?
        - See #3631

Useful sources:
- [Metal Feature Set Tables](https://developer.apple.com/metal/Metal-Feature-Set-Tables.pdf)
- [macOS/iOS version required for each Metal Shading Language version](https://developer.apple.com/documentation/metal/mtllanguageversion?language=objc)
- GPUinfo.org: Vulkan 1.0 features ([android](http://vulkan.gpuinfo.org/listfeaturescore10.php?platform=android)) and Vulkan extensions ([android](http://vulkan.gpuinfo.org/listextensions.php?platform=android)) (be sure to look at other platforms too)

---

_Moved from [#1069](https://github.com/gpuweb/gpuweb/issues/1069)._