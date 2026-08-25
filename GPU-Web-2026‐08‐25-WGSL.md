# WGSL Agenda and Minutes \- Aug 25, 2026

**Chair:** JB  
**Scribes:** DS  
# Attendance

* Apple  
  * Mike Wyrzykowski
* Google  
  * Alan Baker
  * dan sinclair
  * James Price
  * Natalie Chouinard
  * Ryan Harrison
  * Steven Perron
* Mozilla  
  * Jim Blandy
* WESL  
  * Lee Mighdoll
* Mathis Brossier
* Mehmet Oguz Derin

# Announcements/Meta

### Administrivia

* Please start adding topics to [Agenda / Minutes for GPU Web WG Paris F2F meeting 2026-11-03/04](https://docs.google.com/document/d/1d1Lkyhg4ucAxHOhFjt3xvdrxECU9j1ZPdhJenR3IFpc)

### FYIs and notable offline merges

* Adds the \`snorm10-10-10-2\` vertex format to the WebGPU specification and WebIDL definition. ([\#6491](https://github.com/gpuweb/gpuweb/pull/6491))  
* \[wgsl\] Integrate the fragment\_depth proposal into the spec ([\#6299](https://github.com/gpuweb/gpuweb/pull/6299))  
* \[wgsl\] Auto-enable dependent features ([\#6366](https://github.com/gpuweb/gpuweb/pull/6366))  
* wgsl: support swizzle assignment ([\#5268](https://github.com/gpuweb/gpuweb/pull/5268))

# Timebox (until XX:30)

## function workgroup-memory args should be more flexible (WGSL proposed language change) [\#5156](https://github.com/gpuweb/gpuweb/issues/5156)

* JB: examples are clear, has a workgroup of 4 u32  and has no way of passing a subsection as 1 u32. Obviously safe, depends on unrestricted pointer params. Seems like we could support with a slice operation. Would like us to either move to M3 or M4. Would like to solicit a proposal for a slice api. Give big array and get chunk back. Think what's in the spec should work already.  
* JP: I think bufferView addresses the functional need now?  
* JB: Can you do it to workgroup?  
* JP: Yes, we did bufferView in workgroup and storage. Suggest posting a comment to show the bufferView way. Maybe we could do it nicer with array slicing but if bufferView can handle, then it covers the ask.  
* JB: If we can do the subdivision required with bufferView then I think we're good.  
* JB: RESOLVED: post comment showing bufferView version and close issue.

## builtin variables should be automatically available inside kernels (WGSL proposed language change) [\#5153](https://github.com/gpuweb/gpuweb/issues/5153)

* JB: Basically, make WGSL more like GLSL or cuda. Rather then passed as args from entry points just used as globals everywhere. Gives some interesting reasons which are good considerations. However, don't think this is necessary and arguably having things depend on globals and implicit influences make modularity worse and feel like this is not the direction WGSL went. Would like to send to WESL as a real user experience we should account for, but WGSL will close as won't fix.  
* AB: Agree with won't fix. Maybe would have been nicer in the past, there are pros/cons vs how we've done it. You could put in a private var if you really wanted too.  
* LM: The first part looked for sounds like a untracked/trait/interface? A way to say I hae workgroup reduce, I have a version that works with subgroups and one that doesn't, I want a way to abstract that. We want there to be a solution to that problem in WESL and if we come up with something want something that could be adopted into WGSL if chosen to go that way. As far as the second point about the abstraction and passing in the globals and I wish I had an easier way to get the builtins down into my implementation, we don't have a concrete proposal for how to do this contract/traits but if we had one, I think it would be a place you could attach a declaration of a builtin as well. Does that make sense?  
* JB: I think so  
* LM: I could write something with speculative syntax if needed.  
* JB: Might be worth seeing a sketch.  I think the way forward would be through a sketch. How does WESL deal with user stories? Issues? Separate wiki tracker?  
* LM: We have issues with a tag "Use Case". A lot of those are shareable with WGSL.  
* JB: I think they belong in WESL. What we need is a process where WESL has something mature and depended upon there is a way to prompt that to a WGSL proposal.  
* LM: So problems come to us and solutions to you  
* JB: Yes. You're the only place where we have freedom to experiment. Think we want to clone this into WESL use case issue and then close the WGSL issue. I want to get this off the WGSL agenda, but don't want to lose any information. A web spec is so constrained with portability and backwards compat, doing experimentations like this is not suitable, which is why aggressive at moving out to WESL.  
* JB: RESOLVE: Clone to WESL as UseCase and close WGSL issue.

## allow declaring workgroup memory within function scope (WGSL proposed language change) [\#5155](https://github.com/gpuweb/gpuweb/issues/5155)

* JB: Interesting idea. Can have `var<workgroup>` inside a function. Like a `static` in C. Scoped locally but lifetime is larger. A var scoped locally but with visibility shared. Questions about if the function is called more then once, each call get a copy? Interesting idea, valuable UseCase but don't think we want to make the language change. Suggest clone to WESL and close WGSL.  
* LM: First part of problem, I want my API to have reduce workgroup and don't want to expose the name of the workgroup memory and that will conflict. That part is solved by WESL import system with renaming.   
* JB: Then maybe we can just close this given what WESL does.   
* LM: One part to bring up, John mentions compiler writers. If the workgroup memory is inside the function then when writing the vulkan conversion you know the lifetime of the workgroup memory and you could decide to share/not share based on what you know. WESL is not on the inside, so if there is beneficial compiler information we can't help there.  
* JB: The WESL translator does know the callgraph, so it could re-use the same WGSL workgroup global from multiple WESL workgroup temporaries  
* LM: Maybe, if it's all static.  
* JB: No recursion, no dynamic dispatch  
* LM: I imagine ya'll are doing magical/mysterious stuff  
* DS: No, we do as little as we possibly can  
* JB: The drivers do the magical/mysterious.  
* JB: So can we say this is covered by WESL?  
* DS: Yea, WESL or namespaces so suggest close with already covered.

## ~~\[bindless\] Add the proposed WGSL additions [\#5380](https://github.com/gpuweb/gpuweb/issues/5380)~~

* JB: This has been closed.

#  Discussions

## proposal: eliminate the aliasing restrictions [\#5611](https://github.com/gpuweb/gpuweb/issues/5611)

* JB: Implementation is to generate specialized copies of functions based on globals being accessed, the same as unrestricted pointer params, yes?  
* JP: Yes  
* JB: Asked similar question but didn't get down to brass tacks. Confirmed in discussion that the metal restrictions are fine and the implementation is just for the sake of HLSL and is the same implementation technique we already need for unrestricted pointer parameters. So, really just adding a language extension to WGSL to life the requirements of the aliasing section and adjusts the uniformity analysis as needed. Alan sketches two possibilities and suggests the conservative version. That seems good to me. Marked thumbs up from Mozilla.  
* AB: Will take take to get to this as we see it gated on argument buffers which we haven't switch too. We plan to do this but it's not immediate.  
* JB: WGPU will do at the same time as unrestricted pointer params so wont' get to immediate. But this is a serious requirement for bufferView usability so we'll all get to it eventually.  
* AB: Any bindless really. I think you'd be restricted from that, or maybe we don't care due to the pointers.  
* JB: DN said if kept the aliasing restriction will limit bindless and bufferView proposals. So that's why I was thinking we'd have to take something like this. Mozilla agrees we should do it, saw a thumbs up from MW. Next step is a PR.  
* AB: Will be a ways off, spec doesn't need much if there is no implementation to backup with.  
* JB: RESOLVED: Ready for PR.

## \[bindless\] Add uniformity requirements for bind-less to WGSL spec [\#5582](https://github.com/gpuweb/gpuweb/issues/5582)

* AB: D3D and Metal allow this by default. HLSL and D3D have to indicate where you do non-uniform indexing. Not enabled by default in SPIR-V. Using Kai's scripted, looked at whats lost vs bindless. I think this would be preferable then limiting. Not too much lost, seems like relatively old cards and 17 devices out of quite a few. Feels reasonable to allow in non-uniform indexing. Need to annotate in HLSL and SPIR-V in slightly different ways but we can work through. Gives users more flexibility and will become more supported by hardware in the future. Vulkan features to check if it's available.  
* JB: As opposed to native where it gets unrolled?  
  AB: Some driver implementation, yea.  
* AB: THere is a cost to non-uniform resource indexing. If you get the annotations wrong drivers will do the wrong thing. Have seen this with various drivers. I think, looking at descriptor indexing, they went the wrong way. Dont' annotate to make it right, make correct by default and annotate with extra information. Descriptor indexing no longer needs the annotation.  
* JB: We have been treating uniformity analysis as optional in fragment shaders but if I'm following correctly the HLSL annotations are required if we think they maybe non-uniform  
* AB: SPIR-V as well  
* JB: If the user opts out of uniformity diagnostics in fragment shader, would the implementation still do the analysis and then put these annotations on what it can't determine is uniform?  
* AB: Technically what we gave for diagnostics, is a derivative uniformity for fragments and a subgroup uniformity as well. We don't have a turn it off in fragment, you can turn off a few things. Was anticipating either you're really conservative, if this isn't a constant put it on, or run analysis and if it isn't uniform then do it that way, just have to figure out how to store htat information. Would need to transfer to IR in Tint.  Doable just need a design.  
* JB: Naga passes uniformity analysis through to backends, just don't use it. We decided users couldn't opt-out in compute due to barriers. Let them opt-out of diagnostics in frag, so either conservatively make everything non-uniform or to do better run the analysis, suppress the diagnostics if requested but use for emission.  
* AB: Spec says it's always run, just if diagnostic is off you dn't issue diagnostic.  
* JP: If the hardware supports natively, is there a perf difference between uniform and non-uniform or does native make it parity?  
* AB: Have not done analysis but I'd assume parity. If was native then I wound't do the annotation. You'll have to do the ops anyway, so whatever it's doing it's doing correctly so think it's ok. But don't have a benchmark to back that up.  
* JP: Just wonder if value, if we go with 3 and do non-uniform and make it work, is there value to providing feedback to dev when doing non-uniform index as a performance guide.  
* AB: I'd leave up to implementations, a non-error defaulted diagnostic. If multiple implementations want that diagnostic then maybe we standardize the name, but would be off by default and enable d as warning. Tend to be conservative about issuing warnings as they tend to be ignored.  
* JB: Would be surprised if there was no perf difference?  
* AB: would expect code to work better if it's uniform. Could effect all sorts of memory and cache conflicts  
* JB: Had heard that if a wave has a non-uniform index but the indices are sequential then the hardware can load a bunch of consecutive items in parallel. So the values aren't uniform but sequentially increasing across a wavefront but still uniform in that the hardware can do better.  
* AB: describing scatter-gather vs collessed memory. Different then here because different descriptors. The indexing is at what our storage var is now, choosing different vars. Yea, picking consecutive addressees can fetch a whole cacheline and read out of cache.  
* JB: Title says add requirements to spec, but at this point, ok, this is describing future work when bindless is accepted and drafting PRs  
* AB: This needs to be added to the proposal  
* JB: So resolution of this issue is once these concerns are documented in the proposal.  
* AB: As long as we've decided direction and written it down.  
* JB: Mozilla is comfortable with option 3, allowing non-uniform indexing.  
* MW: I think that should be fine with us, option 3\.  
* JB: RESOLVED: Ready for PR against bindless proposal  
* JP: Should we determine today if we want a diagnostic warning?  
* JB: Don't think we need to block proposal PR but good before final PR  
* JP: So a question in the proposal  
* JB: Yes.

## What should go in “Proposals to review” next?

* Bindless  
* texel-buffers  
* sized binding arrays  
* subgroup matrix  
* bindless filterability  
* view instancing  
* multisampled array textures

Top 3:

* Subgroup matrix  
* Bindless  
* Bindless filterability

## Milestone 2 and Milestone 3 triage (if time permits)

* GitHub Project: [WGSL agenda priorities](https://github.com/orgs/gpuweb/projects/7/views/1)  
* [Milestone 2 issues](https://github.com/gpuweb/gpuweb/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Milestone%202%22%20-label%3Acopyediting%20-label%3A%22wgsl%20resolved%22%20-label%3Awgsl)  
* [Milestone 3 issues](https://github.com/gpuweb/gpuweb/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Milestone%203%22%20-label%3Acopyediting%20-label%3A%22wgsl%20resolved%22%20-label%3Awgsl)
