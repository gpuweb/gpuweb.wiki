**Chair:** JB  
<br>**Scribes:** DN  

# Attendance

* Apple  
  * Mike Wyrzykowski  
* Google  
  * Alan Baker  
  * David Neto  
  * James Price  
  * Steven Perron  
* Microsoft  
  * Rafael Cintron  
* Mozilla  
  * Jim Blandy  
  * Teodor Tanasoaia  
* WESL  
  * Lee Mighdoll  
  * Stefan Brandmair (Stefnotch)  
* Iwo Plaza  
* Mehmet Oguz Derin  

# Timebox (until XX:30)

## Triage [issues without a milestone](https://github.com/gpuweb/gpuweb/issues?q=is%3Aopen%20label%3Awgsl%20-label%3A%22wgsl%20resolved%22%20-label%3Acopyediting%20no%3Amilestone)

* JB:   
  * limits discoverability and fragmentation 11141: M3.  
  * shader print proposal:  M3  
  * subgroup matrix 3 issues shaboyan  
    * JB: propose M3  
    * AB: these are extensions to the current proposal. optimistic to think we can do it quickly.  
    * JB: We agreed before that per-element operations had to be a separate feature.  
  * function inlining hints: 11074\.  
    * AB: it comes down to who will drive this.   
    * JP: Screenshot on the board: we did circle it. We think it's relatively lightweight, and we can slot it in.  
    * JB: These are not implemented by our layers, but passed to lower layers.  
    * LM: Folks in the community say it does has a performance win.  
    * JB: Rejoinder is: yes, on your machine and code today.  
    * LM: People say unrolling loops manually does help.  
    * SP: Unrolling vs. inlining. Unrolling is necessary for best perf. I've seen perf wins when you prevent unrolling.  
    * AB: Mesa will always inline.  
    * JB: I'll get this on the agenda.  M3

## Add a proposal for shader-print · [\#11101⁠](https://github.com/gpuweb/gpuweb/pull/11101)

* JP: It's pretty much what I presented at the F2F in slides. At this stage I'm looking for allergic reactions to the idea or initial choices. Also, do the open questions capture everything people want resolved.  
* MOD: Needs to clarify text encodings.  
* JB: How would a user observe the encoding. This produces console messages.  
* JP: One of the options was a callback that would receive the contents of the print, and you could observe that.  
* JB: Ok, so you get JavaScript strings, and the app observes that.  I had some objections to this, e.g. a function that could be defined later, and whether a string would be passed to print later, and then ordering of functions. Then I looked at Naga and it already does all the things I was concerned about. I guess Mozilla has no objections.  
* LM: Print affects reachability. You mention a variable, and it's now live.  
* JB: Yes, they're just expressions, so they get pulled in.  
* JB: Proposal, low bar for proposals. **Resolve to accept this as a proposal.**  
* JP: There are questions to be resolved:  bikeshed the name, whether to do the callback, etc.  I'll file subissues for them. So not ready for PR yet.

## \[subgroup-matrix\] Rename subgroup matrix proposal · [\#11140⁠](https://github.com/gpuweb/gpuweb/pull/11140)

* JB: This PR simply implements the changes we agreed on in [\#11096](https://github.com/gpuweb/gpuweb/issues/11096) last week.  
* JP: Since we're now pulling in enums, we had a discussion about the majorness parameter to load and store. We decided earlier to make it a template parameter. One of the reasons to do that was we didn't have enums yet, and didn't want to pull in enums.  Do we want to revisit that?  Precedent: If a builtin takes a thing that would be an enum, do we choose to put it as param or template param.  
* DN: If it must be a const param, then it feels like a template parameter.  
* JP: We do have other bulletin functions that have const params, like offset. But wouldn't want to change that.  
* LM: Mental model is that parameters are usually dynamic, and template params must be const.  
* JB: Resolved: we do not need to make a change to load/store.  
* JB: Needs editorial review on that PR. Then we can land that edit to the proposal.

## Add unrestricted\_aliasing language feature · [\#11100⁠](https://github.com/gpuweb/gpuweb/pull/11100)

* JB: These changes were discussed general terms in [\#5611](https://github.com/gpuweb/gpuweb/issues/5611). David Neto has requested revisions, and Mozilla is still reviewing this, but I wanted to leave an agenda spot for it just in case.  
* AB: Changes were made. Waiting on re-review.

# Discussions

## WGSL spec limits are not really discoverable and leads to fragmentation · [\#11141](https://github.com/gpuweb/gpuweb/issues/11141)

* MW: We noticed a site that uses webgpu and works on some browsers because they allow higher limits in WGSL, and fails in others. (specifically number of elements allowed in an array.)  Both browsers are compliant with the spec. This is unfortunate, should we do something, to produce a better portability story.  
* JB: WebAssembly also has a set of limits. The JS API requires those limits be enforced, exactly for portability reasons. All these limits are very generous. It seems to me that it would probably be fine in practice if all browsers enforced them strictly.  
* MW: (thumbs up)  
* AB: My concern is mostly that these tend to get set by some bad device out there. A straggler who has a bad driver compiler. While we call these generous we might lower then in the future. And we might add new limits in the future, in order to preserve security. Would be ok taking the backward compatibility break if that happens.  
* JB: Raising/ changing limits have equal difficulty for us.  But we currently have a portability hitch; we shouldn't be doing that. Another consideration is talking about this as a portability hazard.  It seems to me folks writing graphics in anger already run in to specific limits. In the real world of people writing shaders, this portability issue may be a drop in the bucket that we may have no ability to fix because of device variability. Do people have experience with this?  
* MW: In terms of a device holding back limits, then in future we might add feature strata, however we name them.  It would be preferable to have hard limits.  
* AB: What's the real difference between this and a spurious failure. The app will need a fallback path anyway. Where do we encapsulate that info.  
* DN: Concern that the limits were often chosen without data backing it up. They are somewhat arbitrary.   
* JB: We protect ourselves against fuzzers. We enforce certain caps. If we enforce them, we ought to enforce them portability.  
* MW: In regards to breaking sites. This is the first instance of any webgpu site breaking. WebKit enforces these WGSL limits as hard limits.  
* AB: We can have a knob in the shader that allows them opt in to the nonportable behaviour.   
* MW: Like a diagnostic, that sounds good to me too.  
* JB: Are we sure we need another button to press. Seems preferable to pick limits and enforce them. I'm not a fan of having more switches that people flip and may not think a lot about.  
* AB: That example of the web page shows some people are running into those limits, and there may be more. I'm concerned that we've chosen those numbers without a lot of numbers. I would want more due diligence.  
* JB: Does Safari's experience count as due diligence?  
* AB: We've put some values in, and lowered them sometimes, knowing that you could increase them.   
* LM: Your point is the right limit might be higher.  
* AB: The problem is they might be both ways. Most might be fine with higher, and an oddball device might be lower. There's a tension there. I don't think we put hard thought into any of these because we knew we could expose higher.  
* JP: We put some numbers in, then I wrote CTS and ran them on our farm.  And most of the numbers now were lowered to accommodate.  
* AB: Are all limits covered?   
* JP: Original limits were all tested by my CTS. We have added some later.  
* AB: There are also interactions between limits. We can't really captured those.  If we get to the point where all of them are covered in CTS, that's a reasonable place to start.  
* JB: **A next step: ensure all WGSL limits have CTS coverage. Then revisit this.**  
* LM: Sounds like there's a leaning toward enforcing some.  
* MW: I checked; we enforce them all as hard limits, except  6 and 7 in the table. [https\://github.com/gpuweb/gpuweb/issues/11141\#issuecomment-7745762005](https://github.com/gpuweb/gpuweb/issues/11141#issuecomment-7745762005)  

## \[Subgroup-Matrix\] Investigation : Workgroup Matrices and Flexible Dimensions · [\#11078](https://github.com/gpuweb/gpuweb/issues/11078)

* JB: This is something a shader author could do themselves in WGSL. What this is doing is taking something people can write in WGSL now, and building it to a specific language feature, and then passed down to the driver.  
* AB: It's about who can do a better job.  The driver knows more about the hardware, and the right ways to stage the data, etc. In user-space, there's a lot more shader code and variants that you have to juggle. There are a lot of specializations to do this properly. It seems every API has developed a way to do this to allow the driver to apply its smarts. At workgroup level, the code is so much simpler. It's the difference between a naive matrix multiply vs. a very complex blocking scheme.  10 vs. several hundred lines of code. That's a significant reduction in complexity. That's the workgroup variant. The flexible-dimensions one gets you to an in-between state.  
* JB: Isn't it the case that what fits in a workgroup depends on the code itself. How do you choose.  
* DN: Author can generate variants, sweep them for success and perf.  
* AB: Can't remember if every API provides a query for acceptable WG sizes.  
* JB: In Paris the Hugging Face folks talked about publishing an optimized set of kernel variants that are optimized for end-device scenarios. It seems the number of people writing them from scratch seem to be small. There are very few people implementing these operators. Others take those kernels off the shelf. So the simplicity of the code is much less significant. I wonder who is doing a better job.  Ok, so it is something that the shader author could do.  
* JB: Other question is where this can land. We did ask Shaobo to split off the per-element operations to their own feature. Does this belong in that new feature? Or is it sufficiently different in its availability that it needs to be a third feature. Alan was concerned an about explosion of features.  
* AB: I'm concerned about too many features. What is an appropriate amount of functionality to cluster together. We don't have to limit ourselves to the most limited platform, and we don't have to mirror what any particular API's clustering.  We (Google) has to nail down the Metal4 Tensors implementation; we're not done.  I'm ok progressing these proposals  individually and then later deciding how to bundle them.  
* JB: Does the committee have feedback on how valuable this feature is.  
* AB: The only hard feedback we got is from NV, who implemented this first (as far as we know). They said it was very useful. In terms of getting to the same performance for the amount of effort expended, and it's much more maintainable.  They put this into llama.cpp. It would be great if everyone got there.  For D3D nobody has drivers yet to test it with.  
* JB: Proposal says where this has been used: only in llama.cpp?  
* AB: That's a highlight, don't know if it's elsewhere.  
* JB: Is it in Dawn? There's a comment about it.  
* AB: We definitely haven't implemented workgroup scope.  
* AB: NV keeps telling us (Dawn/Google) that you really want workgroup scope: that it's like night and day.  
* JB: Next step: ask Shaobo to **produce a proposal documents (PRs).**  
* RC: That would be good to ask for.  One thing: re the implementation in Dawn. I think that was Felix in discussion about the current submatrix proposal.  
* AB: There are two features in there. Do we keep them together?  
* JB: They are separable collections of functionality. Later we can decide how to cluster them as WGSL features.


## \[Subgroup-Matrix\] Investigation : Compose Subgroup Matrix Operations · [\#11079](https://github.com/gpuweb/gpuweb/issues/11079)

* discussion deferred
