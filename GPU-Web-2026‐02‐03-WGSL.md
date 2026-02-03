# Attendance

 WIP, the list of all the people invited to the meeting. **In bold, the people that have been seen in the meeting:**

* Apple  
  * **Mike Wyrzykowski**  
* Google  
  * **Alan Baker**  
  * **dan sinclair**  
  * **David Neto**  
  * **James Price**  
  * **Natalie Chouinard**  
  * **Peter McNeeley**  
  * **Ryan Harrison**  
* Microsoft  
  * **Rafael Cintron**  
* Mozilla  
  * **Jim Blandy**  

### Administrivia

* Planning another APAC slot meeting at the end of the month.

### FYIs and notable offline merges

* \[process\] New required functionality must be implementable on Compat ([\#5518](https://github.com/gpuweb/gpuweb/pull/5518))  
* wgsl: Propose subgroup-size-control extension [\#5546](https://github.com/gpuweb/gpuweb/pull/5546)  
* Reinterpret/view proposal ([\#5527](https://github.com/gpuweb/gpuweb/pull/5527))  
* wgsl: clarify compute subgroup\_invocation\_id's are dense starting at 0 (\#5520)  
* wgsl: add language feature \`texture\_formats\_tier1\` for new texel formats (\#5526)  
* \[bindless\] Add investigation of VK\_EXT\_descriptor\_heap (\#5530)  
* Update proposals/bindless.md with resolved issues. (\#5504)  
* wgsl: entry point return can have arrays (for clip-distances) (\#5506)

# Timebox (until XX:45)

## enhancement: uniform buffer can use standard layout [\#4973](https://github.com/gpuweb/gpuweb/issues/4973)

* JB: I think this issue was addressed by [\#5347](https://github.com/gpuweb/gpuweb/pull/5347). Just want to confirm; if so, we can close.  
* DN: Done.  
* JB: Resolved close.

## Are "Fine" derivatives guaranteed to actually be fine? [\#4325](https://github.com/gpuweb/gpuweb/issues/4325)

* JB: I think this issue has answers for its questions, and is ready for a spec PR. Just want to confirm with the committee.  
* JB: Made so compat can't use `fine` everything else should be good?  
* DN: When it needs a polyfill we should polyfil. We'll implement and see if it work on some older intel GPUs. Will come back with feedback. If it does work, will accept requirement that fine is fine.  
* JB: Sounds fine. Next step some investigation/implementation

## Can fragment output location be of vecN\<f16\> type? [\#5551](https://github.com/gpuweb/gpuweb/issues/5551)

* JB: Teo came across when reported to Firefox. Firefox incorrectly does not accept f16 return. Spec seems clear that any fp component should be ok, bug for us to fix. Thought might be nice to spec that it must be concrete floating point scalar. True there is no way to spec an abstract float scalar so fine either way, fact is it will always be concrete fp scalar, so nice to say is my thinking. Might be nice to have link to spec so reader can see this includes the various sizes. Think naga has a 64 bit fp extension. So, we might need to make sure that works with this. Take this as editorial?  
* DN: Yea, think so

## Uniformity Analysis \- Conservative Handling of Continues and a Possible Solution [\#5363](https://github.com/gpuweb/gpuweb/issues/5363)

* JB: See Alan Baker’s [comment](https://github.com/gpuweb/gpuweb/issues/5363#issuecomment-3838375506) from last night: I think this can just be closed with no change.  
* JB: Resolved closed.

## Compile time NaN support (Not a Number) [\#5316](https://github.com/gpuweb/gpuweb/issues/5316)

* JB:Do we need to clarify what happens when positions are not nice values? I don’t think the author’s claim is correct that WebGPU culls primitives when vertex shaders include NaN in the position. They’re saying they do get culling when they set the homogenous component `w` to zero.   
* JB: Spec clear we don't provide any portable Nan behaviour. Might show up but might not be ieee, might not show at all. Because of range of hardware we're supporting. Interesting that hte original poster said they are calling primitives by getting positions from the vertex shader that includes nans. Maybe couldn't find it, but couldn't see language in api spec for what happens when vertex shaders produce non-numeric positions. Anything we can add to the spec? Is the behaviour consistent, if it's Inf or nan is it discarded?  
* MW: Think the spec is clear on behaviour in that anything can happen and don't think there is anything more we can offer. Ways for hte user to do what they want without nans' like put outside the \-1,1 box so dont' think they need to rely on this behaviour which is not well formed across GPUs  
* JB: Ok, so don't want to try to promise anything because not consistent in general.  
* MW: Yes  
* JB: Then **resolve to close** with an explanation to the original poster. I'll write that explanation.

* JB: Number of open questions on iEEE behaviour, CUDA specs this?  
* DN: Yes  
* AB: There is full and embedded for OpenCL, embedded doesn't provide it. There are ways in multiple APIs to do this, Metal if default to fastmath have to turn options off. Vulkan has extensions, HLSL would have to look, but maybe not? POtentially an enable extension that may not be supported everywhere. Needs investigation, but can support on at least 2 platforms.  
* JB: M3 kind of thing, would be nice to gather all the requests together to see what we can offer.

## builtins with a 3D variant should all have 1D variants (global\_invocation\_index, workgroup\_index) (WGSL proposed language change) [\#5154](https://github.com/gpuweb/gpuweb/issues/5154)

* JB: Today I’m just looking for a consensus on whether these are desirable and implementable. I want to either close the issue or ask for a PR.  
* JB: Perhaps we could provide linear versions of everything but the global invocation index?  
  * DN: I think that’s a mug’s game.  I’ve worked on platforms that supported 2billion invocations in a workgroup (in some configurations).   
* JB: In issue JP raises issue of overflows for example the global invocation id when flattened, since you can have 64k workgroups along each axis then in fantasy case have 2^48 range and dont' have 64 bit types. Letting thing overflow could be source of confusion giving folks back a vec2 to simulate 64bit doesn't seem better then them doing the math. Maybe global invocation id doesn't make sense to flatten but others we could provide flattened indices for.  
* DN: Personally I think it's cheesy to not support everywhere. Could conceive of a device with a large workgroup size so think separation between global and local is artificially. James recalled a discussion where we could do validation at the time you're encoding the dispatch to say if statically using builtin and at dispatch know workgroup size from shader and the number of workgroups we can do the math/validation in device timeline and error as one of the validation steps. You are not allowed to launch because the launch is too big  
* JB: Right fix shader to use id  
* DN: Yea, weird is we have indirect dispatch. We checked there is validation where we check the values in the buffer and if it's out of range then we zero out the dispatch so we can do the same kind of validation at queue timeline. If the shader will overflow then you get no invocations, same failure mode. Can make it safe and offer all of them.  
  * [https://github.com/gpuweb/gpuweb/issues/5154\#issuecomment-3842900213](https://github.com/gpuweb/gpuweb/issues/5154#issuecomment-3842900213)   
* JB: That's great and agree it's cheesy to not have everywhere.  
* DN: Put comment to this effect in the issue.  
* JB: Resolution is start drafting spec language. In general having the feature is something the committee thinks is nice  
* DN: Always think when writing expression and it's something I want all the time.

# ⚖️ Discussions

## Subgroup Size Control [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* JB: See [subgroup-size-control.md](https://github.com/gpuweb/gpuweb/blob/main/proposals/subgroup-size-control.md) for details. We also discussed this briefly in last week’s combined meeting: [Agenda / Minutes for GPU Web WG meeting 2026-01-28,29 APAC-time](https://docs.google.com/document/d/1zTCJnUWPaX7ot9qCmO2hcSN05OLZxTkEIbwCZAbXGJg/edit?tab=t.0#heading=h.y3rj9pijkwlq)  
* JB: AB was saying this is something Google is getting a lot of requests for. Mozilla in initial reading, one question was given that GPUs can hand you whatever min/max subgroup size you still don't have control over the subgroup size. Portable code  still needs to handle what it sees. In that light is this proposal valuable in practise?  
* AB: How it see it being used, you grab adapter, see what device offers in min/max sizes and then see if you have a specialization you wish to run then say i'll pick this size and i have a shader that uses that size. Either pre-generated or online generator that takes subgroup size and makes a specialization of the shader. You wait until you have the adapter but then you select which shader you want.  
* JB: Better at adapter time then on the queue timeline?  
* AB: I guess it depends if you're making portable then shader at runtime has to handle different value which is less efficient. Can get driver to do some optimization, like using workgroup memory in a certain way, but it's unclear if you can optimize based on that size.  
* JP: Not super worried about portability. Frameworks requesting this already specialize per device. On intel gen Y use subgroups this way. Want extra device to say i'm on this device and i want to set 16 instead of 32 instead of what's just randomly given. Requests from folks who know what they're doing and just want extra control.  
* JB: Other question that occurred to us was that the proposal doesn't spec the min/max for the explicit compute subgroup size limits. Is there in fact, if the spec could set required ranges that have any values between min/max. We were curious if people believe there are values like 32 that are just always available?  
* AB: 32 is pretty common but don't know if it covers all. Some intel are 8 or 16 for example. Don't know of a device which is just 64\. Forget all the mobile sizes  
* DN: Thought img was 128?  
* AB: it's bizarre  
* JB: So they have 128 ALUs?  
* DN: Or they're pipeline  
* JP: Already not required that the general min/max overlap over different devices.  
* JB: Are there devices which cannot implement this? Metal doesn't have a way to do this?  
* JP: Right  
* JB: So metal won't be able to offer  
* JP: If subgroup size is fixed then can trivially implement on those devices, we think on apple silicon it's 32 so you could implement as 32 is the only value  
* DN: Is this a language feature or enable  
* JP: It has to be an enable  
* DN: Ok good.  
*  JB: Then, would encourage committee members to read the text of the proposal and raise whatever issues they'd like to see before we invite the offers to submit a spec pr.

# Proposals to review

Please review the following proposals over the course of the next few weeks, and file issues for suggested changes, unclear text, areas where investigation is needed, and so on. These issues can then be discussed in committee as necessary.

While committee members may always request changes at any point, the hope is that once the committee has resolved all the issues raised and a proposal ‘graduates’ from this section, it is reasonable for the proposal’s authors to begin drafting a PR against the spec itself.

\[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* [`buffer-view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/buffer-view.md)  
* [`reinterpret_view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/reinterpret_view.md) (alternative proposal, but let’s keep discussion of both in \#5338)

Subgroup Size Control [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* [`subgroup-size-control.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/subgroup-size-control.md)

WGSL Proposal for fragment depth (less, greater, any) [\#5342](https://github.com/gpuweb/gpuweb/issues/5342)

* [`fragment-depth.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/fragment-depth.md)