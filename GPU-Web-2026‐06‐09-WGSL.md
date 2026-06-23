**Chair:** JB  
**Scribes:** DS  

# Attendance

WIP, the list of all the people invited to the meeting. **In bold, the people that have been seen in the meeting:**

* Google  
  * **Alan Baker**  
  * **dan sinclair**  
  * **James Price**  
  * **Kai Ninomiya**  
  * **Natalie Chouinard**  
  * **Ryan Harrison**  
* Microsoft  
  * **Rafael Cintron**  
* Mozilla  
  * **Jim Blandy**  
* WESL  
  * **Lee Mighdoll**  
  * **Stefan Brandmair (Stefnotch)**  
* **Mehmet Oguz Derin**  

# Announcements/Meta

### Administrivia

* WebGPU Face-to-face meeting in Paris  
  * Nov 2-6 or Oct 19-23?

### FYIs and notable offline merges

* add multisampled texture array proposal ([\#6256](https://github.com/gpuweb/gpuweb/pull/6256))  
* add viewInstancing proposal ([\#6253](https://github.com/gpuweb/gpuweb/pull/6253))  
* Disallow viewFormats with TRANSIENT\_ATTACHMENT ([\#6267](https://github.com/gpuweb/gpuweb/pull/6267))  
* Relax core\_lhs\_expression grammar ([\#6245](https://github.com/gpuweb/gpuweb/pull/6245))  
* uniformity: remove exit control flow from expressions ([\#6255](https://github.com/gpuweb/gpuweb/pull/6255))  
* Change ordering of alignment requirement conditionals ([\#6261](https://github.com/gpuweb/gpuweb/pull/6261))

# Timebox (until XX:30)

## Create filterability validation proposal [\#5614](https://github.com/gpuweb/gpuweb/pull/5614)

* JB: This looks relevant. The bar for proposals should be low, so I recommend we accept this.  
* DS: One interesting point, there is a case of a bindful filtering sampler combined with a bindless unfilterable texture (like an i32 where there can never be a filterable version). If we add extra API side validation (a pipeline creation error) we can remove the need for a predicated texture fetch in the WGSL  
* **RESOLVED**: accept this proposal

## uniformity: fix visit order for array accessor expressions [\#6259](https://github.com/gpuweb/gpuweb/pull/6259)

* JB: editorial  
* JB: Issue is that the wgsl spec for uniformity does not quite match behaviour analysis \[edit: order of evaluation\] so we missed potential non-uniformity, correct?  
  JP: Not behaviour, just order of operations things. WGSL specs one way, and uniformity builds the graph in the other direction.  
* JB: Right, order of eval doesn't match and this makes them match, so uniformity is more correct.  
* JB: Mozilla thinks we should take this  
* **RESOLVED**: merge it

## More uses of \_disambiguate\_template than expected [\#6269](https://github.com/gpuweb/gpuweb/issues/6269)

* JB: editorial  
* MOD: PR LGTM, small preview issue related to CI  
* JB: Minor simplification to a part of grammar that is just guidance and doesn't change visible behaviour of spec.  
* **RESOLVED**: land with dneto@ review

## \[WGSL fragment depth\] (less, greater, any) portability [\#5349](https://github.com/gpuweb/gpuweb/issues/5349)

* JB: The last meeting’s minutes were phrased too tentatively to be useful. I would just like to confirm that our decision was not to clamp, and that the next step for this issue is to merge a PR to change the proposal accordingly.  
* DS: Also, we should remove `any` as we don't typically use it (we didn't for the original filterability proposals). It's redundant with the not specifying anything case  
* JB: Tried to capture resolution committee had reached but wasn't clear what we decided. Would like to confirm the decision that we could not correctly clamp the output depth to the original depth value in the appropriate direction based on the promises of the attribute and basically, depend on folks not doing bad things. If they do it anyway, it isn't predictable which invocation writes to the render target.  
* DS: Yes, I believe that's correct.  
* JB: RESOLVED: no clamp of frag shader output depth to ensure it only effects pre-existing depth in the way the attributes promise. Next step is PR to make proposal say that.

## wgsl: support swizzle assignment [\#5268](https://github.com/gpuweb/gpuweb/pull/5268)

* JB: awaiting my re-review  
* JB: Went through review round, just need to re-review.

## Add extension subgroup-size-control [\#5578](https://github.com/gpuweb/gpuweb/pull/5578)

* JB: Kai Ninomiya raised some issues in his review.  
* JB: Between discussion between KN and JP about the fact that fragment shaders on intel have smaller subgroup size then compute shaders can accept and there was discussion about if we should have a separate pair of limits where every size in the range is one that a compute shader can support and then there is the concern however that the decision if a subgroup size is supported can depend on register pressure which is unpredictable to the spec. So, we may need to require content to try different subgroup sizes with shader and see if the compiler will accept it. If that's the case, then no need to change the minimum in order to make sure it doesn't include values that the compute shaders can't handle. So can include the frag shader value of 8 in the range. Proposal has been sitting for a while, do not to land something we don't intend to implement as it is then set in stone. Want to get this right, but we should not drag out longer then is useful.  
* AB: Reason we went with not trying to put the extra limit is was forward looking that it was one class of older hardware, in the future this becomes a non-issue. Didn't want to be stuck with limits that are outdated. Something on one set of hardware that may have a problem compiling. If you can distinguish that from any other dynamic compile error, don't think a user could tell. Not gaining a lot of information. Thinking ahead to the future of what we'd like this to look like, and what's the nicest way to support that's why we decided to not go with a separate limit.  
* JB: So, in all hardware except this family of intel devices, the number of subgroup sizes that are announced in adapter info will fall in the same range for both compute and fragment  
* AB: That's my understanding. This is a bug in a particular series of hardware.  
* JB: Then it is harmless to use 8 as the min-shader size because any real content using subgroup size control must be prepared for compilation to fail already  
* AB: More then subgroup size, in general shaders. We make a claim about available workgroup memory but you could fail before that limit for lots of reasons. Being able to tell the user the reason is beyond our control in a lot of cases. Not something where you can tell if you tried this other thing it would work. Whole reason for uncategorized errors. Things under us we can't control.  
* JB: The way i imagine this working is because WGSL has no recursion we could layout the stack and privates in advance. A device driver could compute the per thread data in advance and will try to move as much as possible into registers and then it will have some leftover that it will put in workgroup memory but at any point workgroup memory is limited so at any point based on how well it fit into registers you can get a situation where the device can't handle it and we get an error. Because that's dependent on how it decided to generate the code and the register architecture it isn't something we can predict.  
* AB: I think that's right. Also compiler chicken and egg, subgroup size decides number of registers your using. Not perfect information based on flow.  
* JB: When we fix subgroup size it constrains the compiler more and could make the decision faster but we haven't fixed it so it can't  
* AB: Think so, but don't have backend knowledge  
* JB: IN that case, we can treat the fact the whole range isn't useable as an inevitability so having the range be larger is fine. So we don't need a separate range.  
* KN: I think that addresses my concerns. Don't entirely see the purpose of the min/max subgroup count in the first place if this is how it works. I thought we'd be able to write a test (a compute shader) that does nothing, with no register pressure, but write a test that says it will pass for any of the subgroup sizes in the range. Really want to do that but if we can't then …  
* JB: If an implementation can say \[1, 8k\] and that's compliant, then what's the point. I think there is merit to that.  
* KN: Kind of depends. I want to write that test but if it doesn't pass on the hardware we've seen then it doesn't matter  
* AB: I think it's errata. We should write the test and mark failing on that generation of hardware  
* KN: If that's the only place it fails then that's fine. I would like if we just say min was 16 and not 8, but probably we don't want to change what we've shipped already. 8 is fine. My original comment was can we just say subgroupMinSize=16 and use subgroup size control to prevent actually creating fragment pipelines with subgroup size 8\. But that's not possible if subgroup size control doesn't work in fragment. Was trying to sand off edges, but looks like there are no better changes we can make to do that.  
* JB: That was the 3rd bullet, but doesn't seem implementable.  
* AB: That's due to d3d? \[*checked, yes attribute is compute only in d3d*\]  
* KN: \[clarification on last paragraph, clarified in notes\]  
* JB: So we're in the 'if not' part of the bullet  
* JB: **RESOLUTION**: Have a single range as we do now. The CTS will test that a trivial compute shader can be created using each power of 2 in that range. It will be flagged as expected fail on this generation of intel (like an errata) and drivers will always insist on having the privilege of rejecting a shader they don't like and there is nothing we can do about it.  
* AB: Talked about creating the errata list and this would go on it. We could also fix this in Vulkan and just have on D3D  
* JP: I think it already is, the issue is only D3D  
* JB: Does cts follow the resolution?  
* JP: No, CTS changes landed dynamically test for the sizes and then excludes any that fail from the tests. So it dynamically figures out the edge case in CTS itself. Will need CTS changes to treat as an errata   
* JB: Any objections to have CTS expect all to pass in range and treating this device as errata?  
* JP: Think it's fine.  
* JB: Next steps, update CTS. Once that's done, let's try to not make this come through another iteration. We'll put our approvals on PR.

# Discussions

## Clarification of Sample Mask with respect to Sample Shading \#[5457](https://github.com/gpuweb/gpuweb/issues/5457#issuecomment-4381648696)

* JB: Apologies, going to insist everyone explain everything very clearly because I think we're struggling due to lack of alignment and understanding. If I can understand it then I write it down so others can understand. The underlying issue is that sample mask changes the meaning based on if we're doing 1 invocation per pixel or one invocation per sample. In the per sample case there is no portable information about what the overall coverage of the pixel is. It is the case, I believe, that we do get a sample mask value when we are doing only 1 invocation per pixel. The problem is that we, the spec, don't have any way, that seems to be documented and portable, to force one evaluation mode or the other. There is this priori thing that KN pointed to 4696 where GM wrote tests about number of configurations for various per-sample/per-pixel and it turns out there is variation by hardware and could reduce that by adding sample index invocations to the shader. Not documented behaviour so the driver upgrade could detect fake usage. So, we have a mask that we can't guarantee it has any value in the per-sample shading case. We can't tell when we're in that case. So, it seems like the mask will be difficult to use except in the case of assigning 0 to it to discard the fragment shader output. Is that correct?  
* AB: I think roughly, big problem is not knowing when 1 invocation per sample is occurring. Would be easy to make portable behaviour if we could determine that. Would be easy to calculate the sample mask but if you don't know what it is then you don't know. That was why PM suggested forcing it on in one case and fake the mask. We don't know how to pollyfill vulkan back to a full fragment mask.  
* JB: So what we'd be doing is making sure everyone gets the same value if they took 1 \<\< sample\_index. Sometimes you could get a fuller mask if we could know they were doing 1 invocation per pixel but we can't control when that happens so it would be strange. So, we can get portable behaviour but it's at the cost of making sample\_mask not useful except for the case of discard. (not a discard as it doesn't stop computation, but to disable the write)  
* AB: Still useful for the basic case of not attempting to do multisampled stuff at all.  
* MW: Do we even know if it will give us portable behaviour? We know if sample shading runs it's portable but if one takes a WGSL shader and runs on backends, the backend may optimize out the sample\_index and another one doesn't and then you have sample shading on one backend but not another. In this instance, it's running, but it's hard to prove that the api will be consistent in being able to optimize sample shading or not.  
* AB: Can't make all the behaviour portable. We could define the circumstances where it is portable, but we can't say when you would do sample shading.  
* JB: Wondering what folks are using this mask for and is it the case when people use that and how it's used that they don't care if it's per sample or per pixel invocations? Is that imaginable? How are folks using sample mask given the variety of behaviours on the platform apis.  
* KN: Don't know, but intuitively the sample mask only makes sense in non-per-sample shading. Don't know what you do with it in that situation. If you're doing per-sample shading and you have a sample\_index then you can use that. Don't know why you'd use the mask. But maybe there are algorithms that don't care about mode and you just want the mask? Assume it's this way in vulkan because they had to define something.  
* JP: About the compiler may optimize out sample\_index and push back to per-pixel invocations, our hope is because the sample\_index is used in the polyfill, then the compiler optimizing out then the sample mask derived from it would also be optimized out. Then it being incorrect is fine because you aren't using it. Could be edge cases where it isn't true. Could not think of examples where the compiler would push you back to per-pixel  
* JB: The use of sample\_index being index, isn't a phony that can be ignored, it's a use that generated data that needs to be used for the portability to matter at all. So, a legit as-if rule sense.  
* AB: Wish we knew how big of an issue this was or if we're spending way too much time on it.  
* JB: Ambiguity of the audience we're service.  
* DS: Could we do something we can loosen later?  
* AB: Implementation defined, then can make it tighter later. In this case will work like this, in this other case it will work like this, but you don't know what case you're in. Doesn't tell you when it's happening just what the answers could be.  
* JB: And we're pretty sure we can do those two cases.  
* AB: We're just returning what the api gives us  
* JP: Metal ways gives the coverage mask, not the full  
* AB: Even 1 invocation per?  
* JP: Think we can do this if we do the polyfill for metal and d3d.   
* AB: Happy to weaken, you'll have at least this value (sample\_index shifted) may have more  
* KN: Could say it's exactly one of these 2 values  
* AB: Either whole fragment of value or this one value.  
* JB: Given point we don't know the audience then specifying the loosest thing is the best usage of time.  
* JB: RESOLVED: Specify the loosest possible behaviour which maybe 6266, either way is what we want  
* MW: Sounds good.

# Proposals to review

Please review the following proposals over the course of the next few weeks, and file issues for suggested changes, unclear text, areas where investigation is needed, and so on. These issues can then be discussed in committee as necessary.

While committee members may always request changes at any point, the hope is that once the committee has resolved all the issues raised and a proposal ‘graduates’ from this section, it is reasonable for the proposal’s authors to begin drafting a PR against the spec itself.

\[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* [`buffer-view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/buffer-view.md)

Subgroup Size Control [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* [`subgroup-size-control.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/subgroup-size-control.md)

WGSL Proposal for fragment depth (less, greater, any) [\#5342](https://github.com/gpuweb/gpuweb/issues/5342)

* [`fragment-depth.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/fragment-depth.md)