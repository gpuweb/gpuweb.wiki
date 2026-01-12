# Attendance

* Google  
  * **Alan Baker**  
  * **dan sinclair**  
  * **David Neto**  
  * **James Price**  
  * **Natalie Chouinard**  
* Mozilla  
  * **Jim Blandy**  
* **Mehmet Oguz Derin**

# Administrivia

* Should we have an APAC meeting sometime soon?  
  * JB: How do we decide to have these? Haven't had one in a while  
  * DN: We used to just have them on some schedule  
  * JB: I remember once per month, seems reasonable.

# FYIs and notable offline merges

* Add subgroup\_uniformity language extension ([\#5431](https://github.com/gpuweb/gpuweb/pull/5431))  
* \[wgsl\] add third option for textureLoad OOB behavior ([\#5475](https://github.com/gpuweb/gpuweb/pull/5475))

# ⏳ Timeboxes (until XX:50)

## uniformity analysis: desugar module-scope variables as if they are declared inside the entry point and passed down as parameters [\#5445](https://github.com/gpuweb/gpuweb/issues/5445)

* JB: Proposal from DN for refining uniformity analysis to make more accurate by lowering the shader from using globals to using pointers to local variables from the entry point. Allows uniformity to ascribe different uniformities to private globals based on which entry point they're used from. Seems really nice, beautiful proof that the accuracy can be increased with minimal changes. Question, given that we decided that 5435 (allow subgrup matrix types in private) was not a priority, what is the benefit of 5445? Is it still helpful?  
* DN: In theory, yes. Wasnt' my idea, fell out of feedback from James Lee Jones from Imperical doing a systematic review of uniformity. Haven't heard a bunch of demand for this.  
* AB: The spirv-reader which puts everything in global, have to mash it around to do what we're describing here in the translation if you want to handle correctly  
* DN: That's a translator detail  
* JB: So forces the transformation to be applied, not just for analysis but for code gen?  
* DN: Yes. Current spirv-reader takes globals in SPIR-V and keeps them as globals but inits them in the entry point. That is not friendly and instead the code to translate too would be the desugaring but that's extra work.  
* AB: Think it's the other way around, need to do less ork if this desugar applied. It's coming as a global and that runs afoul of the analysis and we have to do work to make it accepted and we could drop that work as the analysis allows global variables.  
* JB: Ok.  
* AB: Is only root webgpu usecase  
* JB: So this is ingesting SPIR-V  
* AB: Yes  
* JB: yea we have a lot of folks using our spir-v frontend. AB can you make a comment in the issue going over the point you're making? Granted it's not really about WGSL but think in practise it's relevant to Tint and Naga.  
* JP: We have had real uses complain about the lack of analysis here, three or babylon JS. Taking a builtin (like workgroup\_id) in a module scope global and using from helpers and were annoyed they had to re-write shaders to pass through call stack. So a real painpoint  
* JB: Great, then makes sense to prioritize then. No controversy that it's reasonable, or sound, and we have use cases. Should we take this? I think we should get Apples buy in?  
* DN: Yea, JP can you comment on the issue about the use case.  
* JB: Will flag Apple for their agreement.

## Clarification of Sample Mask with respect to Sample Shading [\#5457](https://github.com/gpuweb/gpuweb/issues/5457)

* JB: Think I understand what this issue is describing that when we have a multisampled pixel and we are doing 1 fragment shader invocation to cover all samples in that pixel (just using for polygon coverage and depth tests) then we should be supplying a full mask but it seems that in the case of Vulkan when there is something else which is actually forced a per-sample invocations of the shader that mask only covers the exact sample that invocation is responsible for. If we are doing per-sample invocations effects the value that this variable sees. Is that correct?  
* DN: Lost a bunch of context …. there is a clarification in the spec where the definition of a fragment is more refined. Originally through fragment was 1-1 with invocation of fragment shader. The fragment is the overlap between the pixel and primitive in the framebuffer. Which is what MW said.  
* JB: So if only some converted then fragment is what's covered  
* DN: Samples are selection of points in a fragment. YOu sample from the fragment  
* JB: So primitive cuts pixel and some are covered and some aren't then the fragment is the ones covered.  
* DN: Someone found the text which explained it (maybe opengl spec?). Given that PM did some digging on our side. Vulkan has a mode where 1 fragment invocation can cover multiple samples but not all of them and that's weird, don't know why. PM though that that was weird hardware and we should not support that. WebGPU has no modes to expose that facility, so we should forget about that Vulkan case as we won't exercise it. Saw the issue from GMan about writing to storage buffer writes from multiple invocations being non-portable  
* JB: non-portable because we don't know how many invocations are even running for that fragment.  
* DN: Yea. The filed case shows were we expected 4 and got 1\. It gets weird. Don't want to declare what's happening, needs focused time to restore. Definitely a spec change required.  
* JB: Which issue:  
* DN: \#4696  
* JB: Next committee step? More research? Sounds like investigation on Vulkan confirmed there is only one fiesible polyfill. Sounds like there is agreement on what portable behaviour should be.  
* DN: Not ready to declare that as so.  
* JB: So needs more investigation time.  
* DN: Have at least an editorial fix on defining a fragment better.  
* DS: Can you (DN) please file a bug for the fragment fix.

## \[proposal\] consider having compatible APIs for textureLoad on different types (texture\_2d, texture\_storage\_2d, etc.) [\#5387](https://github.com/gpuweb/gpuweb/issues/5387)

* JB: Wasn't clear that this isn't user error. Seems like they can use the same kind of binding for their textures and can specify the mip level desired and then can have the same code on both sides. Hoping to get either identify a usability issue to fix or close the issue.  
* DN: Think we should close the issue. Runs counter to issues we've had before. Don't add redundant arguments and don't add ignored arguments. Anything to solve this issue adds a redundant argument.  
* JB: Yea, and sounds like there maybe an API solution anyway. DN can you articulate that into the issue and close?  
* DN: Yes.

# 🪦 Issues needing a milestone

## \[subgroup matrix\] Allow subgroup\_matrix types in private address space? [\#5435](https://github.com/gpuweb/gpuweb/issues/5435) 

* JB: Suggest moving to M3 (currently M2). We're discussing \#5445 now, and previous discussion concluded this wasn't urgent.  
* DN: Agree.

## Functions should be able to accept pointers from any address space [\#5492](https://github.com/gpuweb/gpuweb/issues/5492) 

* JB: Suggest M3  
* AB: The way this is requested for don't really want to do. Would be interested if we had templates or generics in that sense, but just removing address space from pointers isn't a great idea in my opinion  
* JB: In general, yea  
* AB: Would rather you can write templated on the address space vs we'll generate all the random code. Don't think that would be a nice bit of code to write and isnt' always simple analysis. OpenCL does this and has issues. Compiler requires inlinign everything and then lowering the address space. Certain rules you have to conform to. It's awkward in the hard cases because for the backends it's different code generated and you need to know where it comes from.  
* JB: Clear some kind of mono-morphiziation is needed. Interested ot hear there is prior art that produces awkward subtle requirements. Maybe instead of choosing a milestone we can close this. Think the committee should be looking for opportunities to increase ease of use. Requiring folks to copy functions that different in address space seems kind of meaningless. But, what you're saying is if it was explicitly generic, some kind of template parameter for storage class, that would avoid the problems of opencl?  
* AB: you'd always know which versions are being instantiated and you'd just fix the call. Same problem any time templates . Need to generate the specialization. Doing ti the other way you don't have the pointer information and have to do an analysis process. LLVM has this. CLSPV to support OpenCL 2.0 had to do this and one consequence was inlining everything which id on't think we want by default.  
* JB: We're already doing this for generalized pointers  
* AB: Not inlining, specializating.  
* DS: I’m inclined to close this with the caveat that we will revisit the same desired benefit when we address generics/templates or a similar mechanism. This comes down to “need templates” or similar. I volunteer to write this comment and close the issue.  
* JB: Resolved to close, with that comment/justification.

## f16 Convenience Polyfills for common gfx functions [\#5482](https://github.com/gpuweb/gpuweb/issues/5482)

* JB: We’re still figuring out which functions could benefit. Suggest M3 except for easy cases (split issue as specific cases are enumerated)  
* JB: More work/research needed on this issue. In general would like to suggest M3. If there are urgent/easy cases can file separate issues into M2.  
* DN: Move pieces means more language features. Chopping it up in to larger pieces means less language features. Can't remember all the cases, derivative seemed easy. Inclined to keep in M2 and spit hard cases to M3. Don't want to chop it now until we know what they are  
* JB: Ok, defer until we know more about which functions need this and consider the precision changes.

# **📚** Proposals to review

Please review the following proposals over the course of the next few weeks, and file issues for suggested changes, unclear text, areas where investigation is needed, and so on. These issues can then be discussed in committee as necessary.

While committee members may always request changes at any point, the hope is that once the committee has resolved all the issues raised and a proposal ‘graduates’ from this section, it is reasonable for the proposal’s authors to begin drafting a PR against the spec itself.

WGSL Proposal for fragment depth (less, greater, any) [\#5342](https://github.com/gpuweb/gpuweb/issues/5342)

* [`fragment-depth.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/fragment-depth.md)

\[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* [`buffer-view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/buffer-view.md)