# WGSL Agenda and Minutes \- Nov 10, 2026

**Chair:** JB  
**Scribes:** DN  

# Attendance

* Apple  
  * Mike Wyrzykowski
* Google  
  * Alan Baker
  * David Neto
  * Natalie Chouinard
  * Ryan Harrison
  * Steven Perron
* Microsoft  
  * Rafael Cintron
* Mozilla  
  * Jim Blandy
* WESL  
  * Lee Mighdoll
* Mehmet Oguz Derin

# Announcements/Meta

### Administrivia

* Thank you to Corentin for organizing a productive Face-to-face, and an inspiring WebGPU meetup\! And thank you to Google Paris for hosting them both\!  
* DN: I was blown away by the quality and depth of the meetup presentations, it’s wonderful seeing stuff getting traction in the field.

### FYIs and notable offline merges

* \[editorial\] Update implementation-approximated link ([\#11092](https://github.com/gpuweb/gpuweb/pull/11092))  
* proposals: mark atomic-64-min-max, subgroup-id as merged ([\#11080](https://github.com/gpuweb/gpuweb/pull/11080))  
* \[subgroup-matrix\] Update proposal for D3D12 ([\#10964](https://github.com/gpuweb/gpuweb/pull/10964))  
* \[bindless\] Allow non-uniform indexing ([\#10960](https://github.com/gpuweb/gpuweb/pull/10960))  
* Add a proposal for uniformity assertions ([\#10959](https://github.com/gpuweb/gpuweb/pull/10959))  
* \[subgroup-matrix\] Add bfloat16 and fp8 types for proposal ([\#11093](https://github.com/gpuweb/gpuweb/pull/11093))  
  * Also metal 4 mappings

# Timebox (until XX:15)

## proposal: eliminate the aliasing restrictions [\#5611](https://github.com/gpuweb/gpuweb/issues/5611)

* JB: The agenda project says this is waiting for spec PR text. Is that accurate?  
* AB: I’ve been implementing this in Tint. Testing. Landed some CTS. A bit more to write. Will write spec text after. Mostly there.  
* JB: Tell me when it’s ready to revisit.  
* AB: assign the issue to me.

## uniformity analysis: refine treatment of module-scoped mutable variables [\#5445](https://github.com/gpuweb/gpuweb/issues/5445)

* JB: The agenda project says this is waiting for spec PR text. Is that accurate?  
* AB: Not in progress.  We view this as nice to have, but not high priority.

## Feature request: textureQueryLod equivalent [\#4180](https://github.com/gpuweb/gpuweb/issues/4180)

* JB: The agenda project says this is awaiting investigation. How are things going?   
* DN: I have draft text that I don’t trust. I have a prototype on Vulkan, WIP Metal, TODO D3D. I am writing dawn end2end tests to check functionality.

## Add subgroup barrier to subgroups proposal [\#4437](https://github.com/gpuweb/gpuweb/issues/4437)

* JB: This is Milestone 4+, but I’m wondering if there is any realistic path to implementing this at present, as it looks to me as if this feature can’t be implemented portably. Could we just close this? I’d like to clarify what’s needed for subgroup matrices, and having issues that are open but that we’ll never actually take up is not helpful.  
* JB: If you could upgrade subgroupBarrier to workgroupBarrier (because it happens to be uniform workgroup scope), then the one semantic difference is a reduced scope of the memory barrier.  
* AB: It would be a vulkan-only feature. It fails our 2-of-three platforms rule of thumb. I don’t like upgrading to workgroupBarrier; if that’s viable the shader author should write workgroupBarrier. Recommend closing the issue.  
* JB: Happy with that outcome. I’ll close, saying it’s Vulkan only, and only of limited utility.

# Discussions

## Remove the need to hard-code texel format for texture\_storage\_2d in shaders [\#4298](https://github.com/gpuweb/gpuweb/issues/4298)

* AB: Being driven by Zhaoming. Still open questions (listed in the slides). Think this should go to a proposal, so we can resolve item by item.  
* DN: There are open questions listed on the last slide in the [F2F presentation](https://docs.google.com/presentation/d/1lgrH5pl-jHu4SNfnRkHdQBprcPkDDUxRor_ovyy8QGs/edit?slide=id.h48a4b2c4871993bd_0_6#slide=id.h48a4b2c4871993bd_0_6).  
* JB: Next step: call for proposal.

## WGSL Bindless Filterability Validation [\#6364](https://github.com/gpuweb/gpuweb/issues/6364)

* JB: dan sinclair [commented](https://github.com/gpuweb/gpuweb/issues/6364#issuecomment-6066557177) that the proposal had been updated, so it sounds like this ready for another look.  
* DN: Dan’s comment also points to the patch with the proposal update. [https\://github.com/gpuweb/gpuweb/pull/11049](https://github.com/gpuweb/gpuweb/pull/11049) It elaborates the HLSL cases.  
* JB: After elaborating all these cases, it shows how it’s all runtime type checking.  At the bottom Dan explains why he ended up not liking the static checking.  
* JB: I wonder what the performance impact, and a little about the developer experience. Having the checks run at runtime means when you make a mistake you suddenly find yourself using a default sampler or default texture. You don’t get an indication that something has gone wrong.  
* AB: It’s a concern about bindings in general. Messing up the matching between the shader and API is always difficult to work through. So it’s not specific to this feature particularly.  
* DN: Not sure if we already talked about debug options to provide poisoned “default” resources. E.g. strangely coloured default texture, or NaN-filled buffers.  
* JB: It’s inherent that getResource would give you a failure value. It still seems reasonable for the user to say “i believe this texture is filterable”, or “not necessarily filterable”. The developer always knows whether the sampler is filtering or non-filtering. If those assumptions are not correct, then it’s nice to isolate that fault at the getResurce call.  Limiting the number of things that are varying dynamically makes things more tractable.  
* AB: We have hasResource, maybe we add a way to get more metadata from the implementation. e.g. combine with shader-print; what the user doesn’t have now is access to our metadata. Add a builtin that returns info about the acquired resource. The combine with the print; that goes a long way to addressing the problem  
* LM: Having the entries being typed as they go into the resource table. It was rejected; can we get an explanation?  
* DN: The fundamental challenge is the mismatch between the index on the API side and the shader side. Strengthening the type check/assertion on the API side doesn’t solve the potential mismatch.  
* AB: The error case will happen a lot.  
* LM: If only we could write everything in WGSL.  
* JB: We have a complex FFI problem. Complex resource types don’t cross that boundary.  
* JB: If you phrase “how do you get the spir-v stuff running on the gpu”. And you can’t statically check that, and you will get UB. So you have to introduce runtime checks.  
* AB: Unless you introduce a filtering or non-filtering sampler type into WGSL, then we won’t solve it. But now WGSL will be special and different from all other shader languages. Everyone has the same problem we have, but lives with it.  
* JB: Nobody has to say it now, and in exchange they get runtime bugs and it’s not debuggable. If that’s how you want to live, then your quality of life will be low.  If so, then fine, do it. People have gigantic codebases, and they can’t just reengineer those codebases. Example Brenan Duncan from Unity. It makes sense for WebGPU as a spec to accommodate those people. The destination we end up at will always have dynamic runtime checks.  
* AB: In a way we’re making it easier on ourselves than other APIs, because we do the bookkeeping to make it safe. If we can surface that then we will help users.  
* JB: change the colour of the default textures every k frames. Then you get sparkles.  
* JB: If we’re committed to paying the price of the dynamic checks, then we should get everything we can from that cost. We should get better debuggability. It may not be the spec’s responsibility. It is a tooling / implementation issue.  
* AB: We can spec getting the additional values out of the metadata we already have. We can encode all of that.  
* JB: The proposal has numbers assigned for various things.  etc.  
* JB: I’ve come around to the need for the dynamic checks. Has anyone looked at the performance?  
* AB: I’ve looked at the generated code.  Usually boils down to selects, which are not too bad. It is loading a bunch of uniform data. That’s cacheable. The logic will take up some registers.  
* JB: The success path does all the loads, which is the slower case.  
* JB: I’d like another week to read and comment on this design.  
* AB: We’re a long way from spec text. Far from spec text for the rest of bindless.  
* JB: How does this proposal relate to the overall bindless proposal.   
* AB: Ok for the main bindless proposal to normatively link to this one for details  
* AB: Could file a sub-issue to add a method to get more metadata than that strictly to support getResource and hasResource, with the goal of supporting debuggability / developer experience.  
* JB: Proceed with overall bindless; I’ll coordinate with Corentin.

Alan: I filed an issue to bikeshed naming for f8 types.  **Please take a look.**  [https\://github.com/gpuweb/gpuweb/issues/11096](https://github.com/gpuweb/gpuweb/issues/11096) 
