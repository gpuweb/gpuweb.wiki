Chair: JB  
Scribe: JB  
Location: Google Meet  
Time:

* **Wednesday, Jan 28: 5-6pm** Americas/Los Angeles, **8-9pm** Toronto, **2-3am** Paris  
* **Thursday, Jan 29: 9-10am** Beijing

## Attendance

* Apple  
  * [Mike Wyrzykowski](mailto:mwyrzykowski@apple.com)  
* Google  
  * Alan Baker  
  * Kai Ninomiya  
  * David Neto  
* Microsoft  
  * Shaobo Yan  
  * Zhaoming Jiang  
* Mozilla  
  * Jim Blandy  
* Intel  
  * Chen, Jie A  
  * Jiawei Shao  
  * Li, Hao X  
* Nvidia  
  * Fabio Bernardon  
* Individual  
  * Mehmet Oguz Derin

## Administrivia

* From Chris Cameron: The Color on the Web Community Group (ColorWeb-CG) will be having a conference call on Wednesday, February 4th at 1pm Pacific time, to discuss HDR APIs.  
  * [https://www.w3.org/events/meetings/4ace4c46-460d-4253-9534-c7b70e847aeb/](https://www.w3.org/events/meetings/4ace4c46-460d-4253-9534-c7b70e847aeb/)  
  * The goal of this meeting is to resolve an HDR strategy common to all canvas APIs (2D, WebGL, and WebGPU).  
  * If the discussion of HDR in WebGPU interests you please join\!  
* WebGL/WebGPU meetup at GDC \- see email for info (to [webgl-dev-list](https://groups.google.com/g/webgl-dev-list) and [public-gpu](https://lists.w3.org/Archives/Public/public-gpu/2026Jan/0001.html))  
  * KN: 3D on the Web meetup on March 11\. If you have anything you’d like to present there, please sent email to Ken. Last year we had too many talks, so this year we may need to prioritize, but please contact Ken.

## Interesting offline merges

* Add a Compatibility Mode explainer doc [\#5514](https://github.com/gpuweb/gpuweb/pull/5514)  
* wgsl: entry point return can have arrays (for clip-distances) [\#5506](https://github.com/gpuweb/gpuweb/pull/5506)

# API

## Missing feature detection for texture-formats-tier1 storage formats in WGSL [\#5524](https://github.com/gpuweb/gpuweb/pull/5524)

* KN: When we added the storage formats for texture-formats-tier1, we didn’t realize that these were being added to WGSL, so it is a language feature of WGSL that it recognizes these formats, so it needs to be feature-detectable as a WGSL feature. Jiawei already has a [PR](https://github.com/gpuweb/gpuweb/pull/5526) up to update the specification to list a WGSL language feature when these formats are recognized. The only actual implementation change that should be necessary (if your compiler recognizes the new format name enumeration values in WGSL texture types):  
  * 1\) accept `requires texture_formats_tier1` in WGSL  
  * 2\) list the WGSL language feature on `navigator.gpu`  
* AB: We looked this over, it seems ready to go  
* JB: Mozilla thinks it’s straightforward, and the rationale makes sense.  When new enumeration values are accepted,then we need a new language feature. Otherwise content can’t tell. Clearly we should do this.  
* DN: thumbs up  
* MW: thumbs up  
* **RESOLVED: take the PR**

# WGSL

## wgsl: clarify that \[compute shader\] subgroup\_invocation\_id space has no holes · Issue [\#5519](https://github.com/gpuweb/gpuweb/issues/5519) (PR: [\#5520](https://github.com/gpuweb/gpuweb/pull/5520))

* DN: This came up when reviewing some CTS. Hey, is the assumption justified? Right now, we say that subgroup\_invocation\_id is within zero and the subgroup size. But the CTS also assumes that we will have invocations from zero up to the subgroup. This is true for compute shaders; we’ve had the test in the CTS all along, so the spec might as well require this. This is **not** true for fragment shaders, because helper invocations are not considered alive. But the goal here is to allow people to use the invocation ids in a dense way, as would be natural.  
* JB: (recap) We're not adding any constraints on fragment shaders, but in compute shaders require to be dense. And it's the observed behavior. Mozilla is in favor.  
* MW: (thumbs up)  
* **RESOLVED: accepted**

## [\#5527](https://github.com/gpuweb/gpuweb/pull/5527): Reinterpret/view proposal

* Rendered: [https://github.com/alan-baker/gpuweb/blob/reinterpret-view-proposal/proposals/reinterpret\_view.md](https://github.com/alan-baker/gpuweb/blob/reinterpret-view-proposal/proposals/reinterpret_view.md)  
* AB: This is a result of some discussions we’ve had in prior WGSL meetings. We took the feedback and discussed it within Google, and decided to bring to the committee what we came up with. Only one of the two should be accepted. We do not have internal consensus within Google as to which one is preferable. This at least shows what the alternatives are and what the variants would look like, for the sake of comparison. We can see what restrictions/freedoms each one offers.  
* AB: reinterpret is like C++, like buffer\_view but no offset. This makes the size restrictions based no the pointer’s root identifier, which is either the variable or the function parameter. You don’t need to trace across boundaries. You could have an array of u32s, and then make a subarray of u32s. This has been prototyped; it’s not too bad.  
* AB: But that doesn’t have great type purity, so view is more restrictive: you can only go to a smaller size type. It accepts an offset, so that you can do the array slicing style of code. We might debate which arguments it should take \- bytes only? Feel free to comment on the prototypes.  
* AB: Open questions: what about padding in the base type? Should we be able to cast from a type with padding to a type that’s dense, and then access the padding? But if everyone’s just going to use arrays of vec4s, then we might as well let them do it.  
* DN: While we were workshopping these ideas, because we value safety, and we have a strong type orientation, the safety gives us the padding requirement and the alignment requirement, so both proposals are more restrictive than C-style YOLO casting. So the three abstractions have their strengths and weaknesses, but they each have restrictions that might not correspond to people’s expectations. Size restrictions, alignment restrictions, and padding restrictions. These are the interesting points that came up in the process of putting together this proposal.  
* **RESOLVED: accept as proposal**  
* AB: Let’s try to keep the discussion in the buffer\_view issue ([\#5338](https://github.com/gpuweb/gpuweb/issues/5338)), since these are really just two alternative approaches to the same problem, so we want to keep the conversation together.

## \[WGSL fragment depth\] (less, greater, any) validation [\#5348](https://github.com/gpuweb/gpuweb/issues/5348)

* JB: Want to make sure these are what we wanted to change in the proposal. DN, expand on your comment?  
* DN: General purpose language on not allowing duplicates. If you have two depth builtins, can you repeat them? Already disallowed. So no change needed.  
* **RESOLUTION: issue can be closed without changes to the proposal**  
* KN: Any other validation we could need other than the duplicate builtin?  
* AB: Should default to the loosest option: Not turning on any depth filtering \[which is what you get before this extension is added\]

## \[WGSL fragment depth\] (less, greater, any) portability [\#5349](https://github.com/gpuweb/gpuweb/issues/5349)

* AB: When discussing internally couldn't decide if we should do clamping or not. If it's an undefined value that doesn't seem portable. Think clamping will be cheap, and we should make it well-defined.  
* MW: (thumbs up)  
* JB: Mozilla agrees unless there's some portability problem but don't think there will be.  
* **RESOLUTION: Require implementations to clamp the returned depth to satisfy the assertion made in the builtin attribute.**

## \[WGSL fragment depth\] (less, greater, any) Metal behavior [\#5351](https://github.com/gpuweb/gpuweb/issues/5351)

* JB: Discussion between François and Mike. Think Mike tested this on some devices.  
* MW: On Metal, this will disable early fragment tests in all cases, which is potentially unexpected. There doesn't appear to be any performance benefit from using the Metal feature. Metal always disables early Z if you write depth. Doesn't prevent adding it to WGSL, but it won't be able to do anything on Metal implementations.  
* MW: Glad to add it to WGSL. If, in the future, Metal implementations are able to use it, then we'll be able to take advantage of the WGSL feature.

# [\#5546](https://github.com/gpuweb/gpuweb/pull/5546) : Subgroup size control proposal

* Rendered:  
* [https://github.com/Jiawei-Shao/gpuweb/blob/subgroup-size-control/proposals/subgroup-size-control.md](https://github.com/Jiawei-Shao/gpuweb/blob/subgroup-size-control/proposals/subgroup-size-control.md)   
* JB: Late addition, committee members haven't had a chance to review. But we have time so let's go over it.  
* JB: PR just adds a proposal, generally lean toward just accepting draft proposal docs. Jiawei can give some introduction/background.  
* JS: Proposal to add a new WGSL attribute to control the subgroup size of WGSL shaders. D3D12 SM6.6 and Vulkan extension. Useful for GPUs that support multiple subgroup sizes. Without this, can only know the subgroup size at runtime inside the shader, so need to have code paths for all possible subgroup sizes on the current hardware. With this attribute we can specialize the shader code for a specific subgroup size. Helps choose workgroup memory size, write optimized shaders, etc.  
* AB: This is a feature we've gotten a lot of requests for. It didn't come with subgroups because it's not implementable on all hardware that have subgroups. It would be interesting to explore whether this can be exposed on Apple \- to be able to say it's supported on all three platforms. But we should have it either way. Lot of benefits to be able to specialize your shader.  
* JB: Mike do you know offhand whether this could be implemented on Metal?  
* MW: Don't know offhand.  
* **RESOLVED: accept as proposal**