# WGSL Agenda and Minutes \- May 19, 2026

**🪑 Chair:** JB  
**⌨️🙏 Scribes:** ds  

# Attendance

WIP, the list of all the people invited to the meeting. **In bold, the people that have been seen in the meeting:**

* Google  
  * Alan Baker
  * dan sinclair
  * David Neto
  * James Price
  * Natalie Chouinard
  * Peter McNeeley
  * Ryan Harrison
* Mozilla  
  * Jim Blandy
* WESL  
  * Stefan Brandmair (Stefnotch)

# Announcements/Meta

### Administrivia

* Fall 2026 face-to-face planning  
  * JB: Mozilla Engineering Summit tentatively set for Sept 28 \- Oct 2  
  * CW: Most likely Google Chrome graphics summit early October.  
  * JB: [Graphics Programming Conference](https://graphicsprogrammingconference.com/) (NL) Nov 17-19  
  * Tentatively: end of October?  
  * Location: Toronto or Paris

### FYIs and notable offline merges

* Specify immediate data API and WGSL \<immediate\> address space ([\#5423](https://github.com/gpuweb/gpuweb/pull/5423))  
* \[wgsl\]\[buffer-view\] Proposal updates ([\#6239](https://github.com/gpuweb/gpuweb/pull/6239))

# Timebox (until XX:20)

## Subgroup Size Control [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* PR: Add extension `subgroup-size-control` [\#5578](https://github.com/gpuweb/gpuweb/pull/5578)  
  * JB: I’d like to get final approval on this PR.  
* JB: Been discussed many times. Looked it over and approved for Mozilla. Had some editorial issues but all the substantive stuff seemed like what we were expecting. Basically ready to go. Kai has a note saying we need implementations and CTS test coverage before landing in spec to get implementation experience.

## private is not a reserved word [\#6264](https://github.com/gpuweb/gpuweb/issues/6264)

* SB: private is not reserved even though public, protected, etc are expected. As far as i can tell, was a wgsl keyword and the code that lists the private words filters out hte wgsl words and because the wgsl list was changed to a context sensitive word, the list is missing.  
* DN: The python has multiple lists, private is deliberately unreserved because we need it for var address space. To my recollection it's deliberately unreserved.  
* JB: It's a predeclared enumerant. You could shadow it with a global variable named private and then you can't declare anything in the address space.  
* DS: In general, we can't add anything to the reserved words list as it's a breaking change, we can remove, but we can't add.  
* SB: Ok, I think we can make it work, it's a bit weird for syntax highlighting but it's ok.  
* JB: Meta issue, more WESL then WGSL, in rust there is no private keyword because it's the default. Everything is private unless said otherwise.  
* SB: Currently looking at both, making private or internal the default. Not sure which makes more sense.  
* JB: Resolution is no change to spec.

# Discussions

## wgsl: support swizzle assignment [\#5268](https://github.com/gpuweb/gpuweb/pull/5268)

* DS: Just waiting for Mozilla  
* JB: Almost through a final read. Seems reasonable. Think swizzle view as the mechanism is really clear. Happy so far. Will get a stamp shortly  
* DN: MR needs rebase but should be mechanical.  
* 

## Relax core\_lhs\_expression grammar [\#6245](https://github.com/gpuweb/gpuweb/pull/6245)

* Allows primary expression on LHS to be a function call.  
  * Needed for buffer view; first time a function returns a pointer.  
* AB: Want to use function calls for bindless and bufferview on LHS. Went with the smallest footprint, could change the grammar. Nothing can do this, so everything that was invalid remains invalid. You parse more but still reject it. Better then making grammar dependant on a feature. Suggest we do it separately. Tested it through tree sitter and have an internal patch for Tint that I've tested.  
* JB: Just turns some syntax errors into type errors  
* AB: Exactly,don't have a reference type so have a generation issue  
* JB: Mozilla is positive on this.  
* JP: You called out that you aren't updating uniformity. Does that mean we have to remember to do so when we add bufferview or bindless using it?  
* AB: That's my plan. Seems way easier then polluting this cl.  
* JB: That makes sense.  
* JB: Resolved to take this.

## uniformity: remove exit control flow from expressions [\#6255](https://github.com/gpuweb/gpuweb/pull/6255)

* Simplifies the graph.  Possible because we changed ‘discard’ to act as demote-to-helper, and we assume reconvergence at the end of a function call.  
* JP: Should be no actual change to the set of programs accepted or rejected. I think it's a legacy thing from the initial creation. Discard affected uniformity, so functions could affect control flow uniformity. We changed semantics of discard, and added convergence after function calls and control flow. So, should be no way for expression to change control flow uniformity, just value uniformity. Implemented in Tint and no change to CTS or any other tests. From our perspective it's essentially editorial but wanted to raise here.  
* JB: Mozilla likes this change, PR is now approved.  
* JB: Resolved to accept the PR.  
* 

## Wgsl: ‘[sample\_mask](https://www.w3.org/TR/WGSL/#sample-mask-builtin-value)’. Should we align cross platform behavior via a simply polyfill or should we leave it as unspecified. I have provided new discussion and arguments  \#[5457](https://github.com/gpuweb/gpuweb/issues/5457#issuecomment-4381648696)

* PM: The long story is SPIR-V implements sample mask differently, in a way that doesn't make sense but is in the spec. Sample shading, according to spec, the bits of sample, only the one being shaded will appear enabled, all other bits will be 0\. So in sample shading mode, won't get the full mask for the fragment. In others you do. It makes sense you do because it's useful information otherwise you'd just use the sample index to get the mask. But this is what SPIR-V spec'd and this is how vulkan implements it. The issue is that this is not how CTS tests, it tests full mask in sample mode (have PR to change CTS).  
* PM: So, why not just polyfill across all devices, MW brought this up (there is an issue tracking). The issue MW as concerned about was that the polyfill forces sample shading in cases where it didn't happen. Have made an argument saying that, yes, it could under rare circumstances. But, because you're potentially in sample shading already, the developer might expect it to happen. Maybe you don't use the result and didn't need it. But that would be my argument, it should not degrade perf and it shouldn't degrade perf in areas not already expected. So, I think we should go forward with the polyfill in sample shading which we can detect.  
* JB: TO make sure I understand, the polyfill forces per-sample invocations but only does so where the developer said they expected per-sample invocations anyway. If they desire to not have per-sample invocations they shouldn't write their shaders using per-sample features. So the optimization you want to preserve is one that developers aren't expecting anyway. Is that fair?  
* PM: That's correct. We estimate based on sample\_index, sample interpolate, etc and then we try to use the polyfil. The interesting part is that it may still not enforce sample shading as you may not use the result of the polyfill. THere are may edge cases, but this is the correct thing to do for uniform behaviour across all backends. My concern is that someone thinks they have a cool feature in one area and then it doesn't work in vulkan.  
* JB: I think it has to be said that, just because devs aren't expecting an optimization doesn't mean it makes a bug difference. It may matter. But, I feel it's more important to have consistent cross platform behavior vs these optimizations. So, I think using the polyfill makes sense. Would be nice if MW was here.  
* PM: We can align on the issue  
* JB: We'll ping MW on the issue  
* DN: Posted my comments just before the meeting to summarize. Editorially, if you dn't use the sample mask and it gets optimized away and we fall back to non-sample shading case, how do we word it. If sample rate shading is occurring then the mask must be this one bit thing. But, if we know there are edge cases, do we say must, or should? How does that translate to CTS tests. How do we handle the edge cases where things get folded away. Say we make the polyfill and it happens that we have attempted for force sample shading, or thought it would happen, but it doesn't happen, then we end up in the bad case (if we didn't correctly predict for example). How do we word this.  
* PM: The way vulkan defines it is related to if you get the fragment shader invocation. That's always correct. The issue in WGSL is that we have something that is effectively the vulkan wording but then uses the word fragment instead of something else. This goes back to the question of is "fragment" being used correctly in WGSL. If you changed the word to be closer to "invocation of fragment shader" then it might resolve the issue, then there is no ambiguity as it's true it was invoked.  
* DN: I'd flipped my fragment internally to be overlap with the pixel square  
* PM: It is, the fragment represented in the pixel area  
* PM: The invocation of the sample shader is the per-fragment thing.  
* DN: Right. So you're saying the edge cases that occur is that now it's key'd off the invocation so the inconsistency for a developer is if it's an invocation per sample or per pixel.  
* JB: We're still not really answer the question of if they get the invocation  
* DN: But we update the CTS to have a single bit for MSAA cases. I'm Ok with this change.  
* JB: I'll ping MW on the issue. It feels like we should have a concrete text proposal to get agreement on. This is an issue, it sounds like we can go to PR from this discussion and get MW to approve the PR. I think we should draft a PR for this. So, the state becomes waiting for PR. We'll want DN and PM to agree on the PR text.  
* PM: We'll discuss offline.

## Wgsl fragment depth ([proposal](https://github.com/gpuweb/gpuweb/issues/5342)) :  Reopened [\#5349](https://github.com/gpuweb/gpuweb/issues/5349) due to trouble implementing the polyfill (to avoid unspecified behavior)

* PM: Similar issue to the sample one. There is an internal document going through the potential issues with supporting this depth compare optimization. One came down to that we agreed to polyfil clamping. That was my impression. Put up a diagram in the issue where I'm suggesting it could be hard to polyfill clamping in a specific case that is probably used commonly in performance situations. I think it's example B in the image which is normal MSAA. 1 shader invocation but it covers the 4 samples. Games style MSAA. In this condition you don't really have per-sample depth from the pixel shader and you can't change those depths. You have the pixel center. There maybe theoretical ways to do it. You *cant'* clamp under these conditions, I think it's impossible. I would argue that this state is common, i'm aware where folks used this kind of feature and you might use it using msaa, especially if you're doing depth-only. So, I don't think the polyfill will work under that case. Under the other cases the poyfill is theoretical, case C is the standard sample shading which we discussed in sample mask. That we could, but would involve adding a few more things where we can get the per-sample depth and clamp that depth. Not impossible but a fair amount of work. What I'm suggesting is we need to re-consider if we do the polyfil, or under what conditions we do the polyfil.  
* DS: So without the polyfil, we have different behavior on different platforms  
* PM: Yea, so if you "lie" and say it's less it might just let it go through, on other devices it might clamp. Haven't seen this behaviour so don't know how it's document. So, yea, different behaviour on different platforms and could be this one device behaves different from another device on the same backend.  
* JB: The effect of the polyfil when it's possible does make the behavior more uniform, if not completely uniform. Not sure if that's good enough to be helpful  
* PM: From the image, the A line is easy to do. C is harder and potentially quite difficult but theoretically possible.  
* JB: In the case of B, it's just het depth are all in fixed function so wen can't intercept or deal with them.  
* PM: There could be way, you try to reconstruct the depth at each sample (questionable) and could try to do masking to mask the sample out to be discarded. Just don't know if that will work. Having been working on reconstructing position and depth, not sure if that will work.  
* DS: Can we differentiate the cases to turn on the polyfill  
* PM: We know if we have greater then 1 sample, so we know we're multisample so should be able to detect and do the right thing  
* JB: It's clear if there is multisample. Spec could have a carve out saying for multisampled that lying about depth may mess up depth buffer. I think it's worth, when we can, to provide portable behaviour. That's one of the benefits of portable behaviour and addressing platform variation. Should try to salvage as much as we can. If we can't in multisampled, don't promise that, but we do promise in non-multisampled case.  
* JB: Is there a correlation between wanting to do conservative depth testing and multisampled? Like would folks just not want to make the promises that require clamping or are they different concerns.  
* PM: I can see where i'd want to use this with MSAA (so B). Lots of time using depth buffers when want to use MSAA.  
* JB: Think this diagram is pretty helpful and think probably we should give folks a week to digest before making a call on this.  
* JP: Not super convinced we want to go out of our way to get portable behaviour. Like, OOB we allow a range of behaviours as long as they're safe. You're only in this if you mis-use the API, is it worth the effort to be portable. If it was trivial, sure but …  
* DS: I thought it was common?  
* JB: You'd do B, but you aren't satisfying the requirement that depth is actually less then.  
* PM: Why are we trying so hard to allow incorrect behaviour. Contrasting to sample mask it's a feature that is really useful that doesn't work elsewhere, This is a buggy usage, i'm not using it incorrectly.  
* JB: We could maybe have linting tools in the future to handle identifying this in dev tools instead of putting effort into the spec.  
* DS: Didn't realize this was specifically for the invalid case  
* JP: Yea  
* JB: The feature is how we promise to adjust the depth value, if it says it will go in only one direction but it goes in another, that's where the clamp matters. If we don't think we need to provide portability if they make a promise and break it then we don't need the polyfil. I think the portability issue cause problems if they arise from bugs or not. The general strategy of trying to make things portable really shouldn't be sensitive to if the behaviour is intentional or not, just if it's possible or not. That said, this specific behaviour may not be that big of a deal. When this goes wrong, you just get raster differences around the edge. We already tolerate differences in raster. We don't fully specify that.  
* PM: Is that just the edges?  
* JB: Right it could be wildly in the primitive so all over the place.  
* PM: You could do a polyfill that just rejects on the center. MW also mentioned it will allow anything to go through.  
* DS: We could let this be loose now, but we could tighten it later if folks complain about the non-portability  
* NC: And this gives us the flexibility in the future if we need it looser.  
* JB: Think we should lean toward making it useful across the board. I think this is an area where we tolerate a bunch of stuff so don't think it will ruin webgpu if we don't clamp. That is the future proof decision, to not clamp.  
* JP: \#5349 was the portability issue. There is a thumbs up from MW to do the clamping.  
* JB: My impression is, we've decided it's best if we do not clamp. Harder to implement then we expected, only dealing with incorrect usage of the api, no security consequences, also more future proof to add restrictions when folks tell us they're running into difficulties as opposed to removing restrictions we've already imposed. 