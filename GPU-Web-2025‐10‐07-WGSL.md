# Attendance

* Apple  
  * **Mike Wyrzykowski**  
* Google  
  * **Alan Baker**  
  * **dan sinclair**  
  * **David Neto**  
  * **James Price**  
  * **Peter McNeeley**  
  * **Ryan Harrison**  
* Microsoft  
  * **Rafael Cintron**  
* Mozilla  
  * **Jim Blandy**  
* WESL  
  * **Lee Mighdoll**  
* **Mehmet Oguz Derin**

# ⏳ Timeboxes (until XX:20)

## Uniformity Analysis \- Account for break if expression uniformity [\#5277](https://github.com/gpuweb/gpuweb/issues/5277)

* DN: Ran through Tint and confirmed it's rejected saying the condition is non-uniform and thus non-uniform control flow reaching barrier. Discussion on how it happens. JP pointed out we add the edge already in Tint. Squinted at spec and deduced that the edge is missing because the CF' around the expression embodies the fact the evaluation of the expression induced non-uniform control flow or not. The Value node V represents if the value is non-uniform or not. Those are 2 separate things. The information from the value does not propagate outside the loop. That's my 75% confidence statement of whats going on. Want to do some more deliberation but leaning towards the issue is right and we should modify the spec as suggested.  
* JB: Next step, let DN finish looking and we'll get a PR  
* DN: Will confirm with JP and AB and make sure we have a consensus. Balls in my court.

## Reintroduce source maps [\#4844](https://github.com/gpuweb/gpuweb/issues/4844)

* JB: Last week, talked briefly but a lot of issue updates. Identified what we want, devtools and console to let devs use errors relative to source they wrote. Question is how much do we need to be involved. What does WebGPU itself need to do. Lots of discussion. gmann comment that explains a whole bunch of stuff which begins "just as a point of reference". Great background. Think we all agree that webgpu implementations themselves do not need to be fetching source maps, parsing source maps or applying source maps. CompilationInfo should always just give positions within the WGSL that was presented to theAPI. We, as a spec committee, don't need to be involved in applying the info. Question is, what do we need to do to allow devtools to apply post-facto. Gmann shows what v8 does for javascript. V8 errors are not source mapped but the console magically maps it for you and the debugger does the same. Remaining discussion is what plumbing is needed to help devtools do that.  
* LM: Sounds basically right. One question to ask is, here we're talking about source maps that come from a transpiler and so we want the user to be able to see the user errors from WGPU or Tint in the transpiled source. In the back of mind is someday we might want to have errors show up in the spir-v. Er, source maps show up in the spirv or equivalent backend so that some downstream tool could see the original source.  
* JB: Like renderdoc or something. Someone debugging the browser itself.  
* LM: Think that isn't the most important thing to do first. That's a secondary feature. Wanted to ask the question because it's likely that future will come to pass and suggesting now the source maps are embedded in the WGSL as a comment in the typical case. And think, in the future if you wanted ot make source map info for the spir-v backend the webgpu implementation would have to parse that out of the source map comment.  
* JB: For the sake of this issue we should try to avoid preventing things like that but don't think we're ready to discuss what is necessary to implement that level of service. That's a degree of processing that Gregg has excluded from his discussion. He's adamant that the webgpu implementation should not need to know what's going on and what you're proposing that the platform we translate too has the debugging implementation for that language generated based on the source maps is a whole new area and think we want to box that into a separate proposal.  
* LM: Agree it isnt' a priority for now but looking ahead, would be a separate field then the source code.  
* JB: Tools like renderdoc are a player that is not present in the JS or WASM world. Something that looks behind the implementation at a different level.  
* DS: Is there something other than SPIR-V that  you would pass down through?   
* LM: I think there’s something in MSL  
* DS: MSL is based on C++14 so should have \#line  
* JB: Big discussion and don't want to have here today. Remaining question, do we have a comment syntax. The source map spec, not the ECMA spec as it doesn't mention, the source map spec (also an ECMA standard) has per-language instructions. The source map spec says if you have one embedded in CSS you do this, in ECMA you do this. Might make sense for webgpu to do the same. To not talk about it in the spec but submit to the source map spec to get recommendations. At the least, publish something on [webgpu.github.io](http://webgpu.github.io) which is being setup. Have some ancillary supplement that specific if you're going to put in WGSL here is the common way to do it. To be honest not super enthusiastic about putting things in comments. Looking at the source map spec, what it does to make it work is kinda ugly. Talk about if you regex here is what you do. If you parse, here is what you do. WGSL doesn't have strings, yet, but that does avoid some of the confusion. The reason the regex and parsing give different answers if you put something that looks like a source map comment in a JS string you don't want to pull that out. Hope we don't make a real mess of different people using different techniques using different results. That's the risk with the comment syntax.   
* JB: The second thing to worry about is how do you connect a popErrorScope error data to the right module so you can find the right source map. Or, if you get uncaptured error, the error object does not help find the right module. Gregg had some ideas that needed to control error scopes, and sometimes you don't have that control. Was wondering if it would make sense to have compilation info include a pointer to the module. If it was a field o compilation info given the module could lookup whatever you want. Can have an addon property, or in a map, or weak map. Similarly with the error can add our own fields, we can subclass, yea? So could have the uncaptured error event supply the module an then would be a nice clean way for the handler of the error to know what they should do. Would be an API change, but not a source map specific change. Just more error information.  
* DN: Would worry about this always being on. Maybe request this appears don’' want every impl to store for every shader it saw  
* JB: No errors for shaders it forgot about  
* DN: Right. Does this ever happen at pipeline creation time?  
* JB: I assume so.  
* DN: So, if i have a game with 10k shaders and run for an hour and create a new pipeline combination get an error so i need the error  
* DS: You need it to make the pipeline anyway  
* JB: When the user creates the pipeline they have to supply the shader anyway.  
* DN: Once done createShaderModule want to throw away the shader source, at least in principle.  
* JB: All I'm suggesting is that the module object be supplied. So what information that module carries I don't know. Gregg talked about using the label on the module as a key to look things up. That seemed fragile and we could do a better job. Make a more solid connection if we provide the module. Is there a case where we want the diagnostic but the GPUShaderModule value (JS value) is no longer around. Think it's always when we're creating stuff that requires the user to have supplied the module. If that's not true, then we have an issue, but if it is true it's easy to supply  
* DN: What about equality testing. Two shader modules, that dedup on the backend so it ends up being different from what the application layer is tracking. Full of questions.   
* JB: Basically agreed there would be some kind of comment but don't necessarily think we need to be in the WGSL spec, so discussion is in the API side.

## Handling dynamic Metal maxThreadsPerThreadgroup [\#5315](https://github.com/gpuweb/gpuweb/issues/5315)

* DN: Sounds like impl issue, no spec changes required  
* JP: Maybe discussion around issue, but can wait.

# ⚖️ Discussions

## Proposal to add subgroup\_id built-in value [\#5332](https://github.com/gpuweb/gpuweb/pull/5332)

* JB: Mozilla thoughts, as proposal lets take PR. Great PR to go into. Corentin and I are enthusiastic to land proposals and then make issues against the proposal. Better use of github to have conversations.  
* AB: Main question, enable vs language extension. Don't know, what do people want?  
* JB: Mozilla had questions that bear on that. First, do platform APIs number subgroups within a workgroup differently. Must webdevs assume that number varies per platform relative to the local invocation id  
* AB:Do you mean a chip on D3D vs Vulkan or?  
* JB: If i write content using WebGPU will i see a different id  
* AB: Should not assume a relationship between local id and subgroup id. Vulkan may have started making requirements, but in the beginning, don't ever rely on this. If you want to use subgroups, make your own index by doing \<math\>. That was the recommendation for a long time, may have changed in a recent spec but that's what I'd tell people based on how far back we go on hardware. Could put in spec, if you want to generate one an id relative to subgroup \<example\>.  
* JB: Does this relationship between subgroup id and local invocation id vary from one dispatch to another on the same device? How constant is it?  
* AB: Should be constant per compile of the shader. The shader is code-generated to use those ids in a specific way and going to have decided about how they're assigning registered where they store the values. I"d expect it to be constant  
* JB: Can we spec that?  
* AB: I'll look into that, can't say with certainty right now.  
* JB: If it was true would be useful  
* DN: THe polyfil suggested does not have that property  
* JB: Right, this is why we brought it up. In the past as WGSL polyfill, it seem,s generally we provided polyfills that behaved the same as the native functionality would be have if it was present. In this case the polyfil has the properties but if you switch to native you'll see different assignments. So, our concern about the polyfil is that it might make things hard to test. Have the newest D3D shader module, then one dev might get polyfil and one might get native and cant' figure out why they get inconsistent testing. But, it is the case the number is not portable over platforms to begin with (testing on mac vs linux points out the number isn't stable) then the difference of polyfill being different from native is no additional burden. If the polyfill isnt' causing new testing complexity then makes sense for us to provide and thus language feature. If it turns out the polyfill means dev needs to know they're being polyfilled then better to be an enable extension and then let people polyfill themselves if they see at device creation time the feature isn't there. Then they can provide their own implementation. Leaves control in their hands, know whats going on, know variants, less confusing. Decision of language vs enable comes down to how well behaved the polyfill is for testing/development.  
* AB: Run to run as the potential to change the ids if using the polyfill. Not the nicest feeling in the world. I'd expect most hardware, when generated, i don't expect it to change. Don't know if I would rely on it, but goes against user expectations. Needs investigation.  Would point out you're misusing it. Don't know if that's a good thing or not.  
* JB: If something is going to vary,would like it to always vary so you discover it immediately. To discover something is 99% non-varying and the 1%gets you, not great  
* AB: Could have a way for someone to always polyfill. Don't like as a language thing. If you had your own attribute then you could force it and test things.  
* JB: Not possible to make a deterministic polyfill because it has to do the atomic trick  
* DN: You can sort but it takes resources and times  
* JB: 2 ways to make valuable polyfill, one is rocksolid and always the same, other is chaos monkey polyfill that gives a new value every time. If you pass that one you're ready to ship.  
* DN: Trying to picture someone using that option, laudable goal, but not largest fraction of people that use that  
* JB: We do this in firefox to disturb all scheduling  
* AB: LLVM has a compiler mode that reverses set orders and things to make sure not relying on point ordering or things.  
* JB: Probably not widely used  
* DN: But when it is it will be well loved. May make sense as a global option.  
* PM: If we have something that is rock solid but not as performance but applies to 1% or 5% why not do that? Then eventually HLSL and things will get this feature and we wont' have the problem.  
* JB: So, take the polyfil that's slow but well behaved.  
* PM: If worried about that edge case  
* AB: How much slower is it?  
* DN: Don't know, as slow as sorting by the number of subgroups, i think. Something like that. Will take as homework.  
* JB: Sounds like, we're good taking proposal and then we can make issues for these discussions.

## Proposal for subgroup matrix feature [\#5335](https://github.com/gpuweb/gpuweb/pull/5335#top)

  * Key changes from what's in the doc in the Dawn source tree:  
    * change name of the extension  
    * pull subgroup\_id out to a separate feature  
    * describe relation to the HLSL linalg proposal.  
* JB: Another PR that adds proposal, think we want to be liberal at accepting proposals and beat the tar out of it in further discussion. So, Mozilla things this looks good to accept as a proposal.  
* AB: One that one discussion, think that's basically a request for precise information. A lament that we can't provide a feature to select a subgroup size. If a driver gives 2 subgroup sizes and picks the larger, you can't run at the smaller that's invalid. It just won't work. Unfortunately, can we get the most precise information from the driver, and in the future could we do better, not a lot of intersection  across platforms. Not a lot that can be done right now for that request.  
* JB: Thoughts on accepting  
* DN: Two thumbs up  
* MW: Thumb up.  
* JB: Great.