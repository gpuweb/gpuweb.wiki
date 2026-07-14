**Chair:** JB  
# Attendance

WIP, the list of all the people invited to the meeting. **In bold, the people that have been seen in the meeting:**

* Apple  
  * **Mike Wyrzykowski**  
* Google  
  * **Alan Baker**  
  * **dan sinclair**  
  * **David Neto**  
  * **Natalie Chouinard**  
  * **Ryan Harrison**  
  * **Steven Perron**  
* Mozilla  
  * **Jim Blandy**  
* WESL  
  * **Lee Mighdoll**  
* **Mehmet Oguz Derin**  

# Announcements/Meta

### Office Hours

* **Wednesday 10am-10:50am**  
* [**https://meet.google.com/xrp-hpck-vmy**](https://meet.google.com/xrp-hpck-vmy)  
* Everyone welcome  
* Mass calendar invite will have been sent out  
  * If you still need an invite, add your email here:  
    * [kelsey.gilbert@mozilla.com](mailto:kelsey.gilbert@mozilla.com) (example)  
    * 

### Administrivia

* Please start adding topics to [Agenda / Minutes for GPU Web WG Paris F2F meeting 2026-11-03/04](https://docs.google.com/document/d/1d1Lkyhg4ucAxHOhFjt3xvdrxECU9j1ZPdhJenR3IFpc)

### FYIs and notable offline merges

* wgsl: refine sample\_mask definition for sample-rate shading ([\#6266](https://github.com/gpuweb/gpuweb/pull/6266))  
  * Closes: Merged sample\_mask relaxation \#[5457](https://github.com/gpuweb/gpuweb/issues/5457#issuecomment-4381648696)  
* Add extension \`subgroup-size-control\` ([\#5578](https://github.com/gpuweb/gpuweb/pull/5578))  
* wgsl: Define a "fragment" more carefully ([\#6314](https://github.com/gpuweb/gpuweb/pull/6314))  
* \[wgsl\] Integrate the fragment\_depth proposal into the spec [\#6299](https://github.com/gpuweb/gpuweb/pull/6299)  
  * Approved, now waiting on CTS.

# Timebox (until XX:20)

## \[wgsl\] Create a proposal document for enum support. [\#6327](https://github.com/gpuweb/gpuweb/pull/6327)

* JB: New proposal. Should accept and consider milestone. The issue [\#4856](https://github.com/gpuweb/gpuweb/issues/4856) is currently in Milestone 4+.  
* DS:  similar to enum class in C++ in that you specify underlying type i32 or u32.  open questions about conversions. Also a bitmask variant. Try to maintain safety (can only assign to defined values, or values that are ‘or’ of bits in the mask).  Filed a few subissues to track open questions.  
* *Consensus to land the proposal.*  
* DS: Likely talk about this at the F2F, and propose move it to M3.  
* JB: Mozilla is fine with moving \#4856 to M3.

## The ordering operations on distinct atomic objects is guaranteed for read-modify [\#5572](https://github.com/gpuweb/gpuweb/issues/5572)

* JB: It seems this isn’t widely implementable. Want committee agreement to close.  
* JB: Suggesting we close this issue  
* DN: SGTM  
* JB: Resolved, close.

## \[immediates\] Support Array type in Immediate Blocks [\#5555](https://github.com/gpuweb/gpuweb/issues/5555)

* JB: Previously resolved as “No change”, but this is still a feature that we could implement. I’d like us to choose a new milestone for this.  
* JB: Could implement, M3 or M4+?  
* DN: Happy with M4+, willing to hear feedback.  
* JB: Mozilla is fine with M4+ as well

## wgsl: support swizzle assignment [\#5268](https://github.com/gpuweb/gpuweb/pull/5268)

* JB: Added indexing of swizzles for assignment.  
* JB: DN noted that the platform shading languages support this. Is that intended as evidence for the value of assigning to indexed swizzles, or does Dawn actually implement WGSL swizzle assignment in terms of the platform shading languages’ swizzle assignment? I would have thought that WGSL’s behavioral requirements were too strict (and appropriately so\!) to be able to trust the platform.  
* JB: List minute excitement. Dynamic accessing of swizzles to produce references. First question, I thought I saw a question about the uniformity requirements of these indices, did I imagine that?  
* DN: Don't recall anything like that  
* JB: Discussion in issue is about, the underlying platform languages support it and I was wondering if that was intended as evidence this is valuable and expected, or if dawn would implement wgsl swizzle in terms of platform swizzle.  
* DN: The second is false, we don't trust the underlying platform to get the behavior right. This came from a review from AB where he didn’t realize this was excluded. I'd left it out of the original proposal and we could tweak it later. His argument was we don't want to have to add a language feature about this in the future for this small confusing thing. Seemed easy to add for completeness sake. Once I whiteboard it, it seemed simple and the spec change was small. Not implemented in Tint yet, but will do so if this is accepted.  
* JB: Just have a lookup table to map i to something reasonable  
* DN: Can be dynamic  
* JB: A swizzle view’s index list is still always statically determined, right?  
* DN: Yes, no dynamic swizzle but you can have indirection of i into the swizzle index function.  
* JB: Take index, clamp and lookup in table and use that as the index. Wonder if that's what users expect they're getting  
* DN: No idea what they expect, but it does help composibility.  
* JB: Nice substitutability thing. Category of things you can index is the same what you can assign to which is nice. Reassured you aren't using platform swizzle.  
* JB: Thanks for clarification, will do a proper review  
* DN: Been making each change small and incremental so should be able to pickup where you left off before.  
* JB and Apple to re-review

# Discussions

## proposal: eliminate the aliasing restrictions [\#5611](https://github.com/gpuweb/gpuweb/issues/5611)

* JB: This seems urgent, if buffer\_view is to be usable.  
* JB: Bufferview has CTS and impl  
* AB: Was going to check if we're good to land  
* JB: Text is approved, just blocked on cts. But, without this can only make one slice from buffer and that just kills it. Felt like we should bump the speed of this issue. The final status of this, AB commented a week ago  
* AB: Was looking internally, spec wise biggest change is uniformity analysis which does function variable analysis which assumes no aliasing. To assume aliasing have to tie variable values together or say can't alias something sensitive to uniformity which I think is our preference. Could downgrade that to all edges in the graph in the future. Could start with changing the rules os you just can't do it for uniformity. Still based on uniformity diagnostics, if this is in the error set and aliased then issue a diagnostic.  
* JB: Another possibility perhaps we could have operations on buffer views that split it at an offset, giving 2 buffer views which are disjoint. Can statically know it doesn't alias. If user knows order of offset they're using (which side of the split they want) then would like folks chop up the buffer statically.  
* AB: Worried talking about 2 things. Uniformity only effects function. Any global is non-uniform and for buffer view, only a problem if first a bunch of views and then pass to a function. There is a usability issue but not that you can't take multiple buffer views.  
* JB: Ah, was confused about that. Your preference is option 1 from the issue, issue error if aliased must be uniform at function call  
* AB: Have options along the lines of if one of the param is int and the other is float, won't alias in WGSL at function scope. If one is a structure it might alias. Could do type based to tighten it.  
* MW: With regards to buffer view don't think removing aliasing restrictions is an issue if you only write to one type of the buffer in any execution and the compiler can prove that.  A little different  then in one of the issues. In bindless so far , wouldn't be able to reinterpret the same buffer view as multiple types and perform writes from different types from the same buffer.  
* JB: To be explicit, mentioned, in the issue, the expected implementation strategy is the same as for unrestricted pointers where we just lower all accesses to index's anyway, so gets around backend restrictions.  
* AB: Generally yes. Metal could potentially be different but for SPIR-V and HLSL would extend that to more places. We already do those transforms, would just apply in more places. Would look at the aliasing requirement before doing it everywhere.  
* JB: LOoks like Metal could just work.  
* JB: That's what I wanted out of this discussion. How much of buffer view it blocks. Not blocking slicing and dicing storage buffers. So, really only the other uses that we need to be concerned about. Probably buffer view is more usable then I expected.  
* AB: Aliasing rules will be blocked on Dawn getting to argument buffers. In progress but behind other work.

## [M3](https://github.com/gpuweb/gpuweb/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Milestone%203%22%20label%3Awgsl%20-label%3Acopyediting) refinement at Face-to-face meeting

* JB: Last year ([M2](https://github.com/gpuweb/gpuweb/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Milestone%202%22%20label%3Awgsl%20-label%3Acopyediting)) we settled Bindless, Subgroup matrix, texel buffers, uma, R64UInt

<img width="856" height="481" alt="image" src="https://github.com/user-attachments/assets/e7038f5b-4cb4-486c-b9c1-2b94225f7d84" />


* JB: After the f2f will retire M2 and new work will be M3. Doesn't have to be, but assume that's how it will be organized. Just had a meeting between Moz and Goog and marked up whiteboard from Mountain View F2F. A lot of these are done.  
  * conservative depth done  
  * swizzle assignment just finishing  
* JB: A few things with proposals and others have landed. Due date was a joke, but not doing too badly. Of the things we have here are there any that jump out as things they'd like to work on. What happens after bindless. Once bindless is done what kinds of things should we prioritize.  
* LM: a lot of folks would be interested to take out uniform buffers and mirror over to host. If that's a spec or tool issue  
* DS: I dont' think we know what folks want. Would be good for WESL to try  
* AB: Scoping issue here, didn't agree on info or formats. Need something actually solid. GM did a library to reflect data types.  
* LM: Interesting tool interactions. If emit, want it in the host code type system.  
* JB: WHo emits what  
* LM: Create a WGSL struct and want to use in Rust or Typescript want to have a type on the host code side. That's obviously a tooling issue, not a browser issue.  
* JB: Right, in the browser is too late, need at compile time for typescript/rust.   
* LM: Right, so folks might want, at least that I hear, is that folks want it smooth from host code.  
* DS: I think we punt that to M4 or M5 bucket.  
* JB: Interesting it could be scoped to types.  
* DS: and group, binding, location, etc  
* LM: Have heard it come up before, would be useful to know if WESL should put some attention in.  
* MW: Two things Apple is interested in is UMA and tile shader/image block extensions. Have not made proposals yet.  
* DS: Looking at ray\_query and acceleration\_structure  
* JB: For AI, subgroup\_matrix and probably more float types. Like bfloat?  
* AB: There are a lot of them now  
* JB: In WGSL would have to spec the bit layout of these things, not a big issue for the spec, just a floating point type  
* AB: Depends on how useful. The Fp8 can't do everything, they're just for subgroup\_matrix so can convert and do matrix ops but if you want to do things things have to convert  
* JB: So there are pack/unpack ops?  
* AB: Yea, just conversion operations.  
* JB: How much do folks want to use it for inference, do we know how important it is for the audience?  
* AB: Other teams inside Google do want to use them  
* JB: So, would broadening the set of types for AI rise to M3?  
* AB: Have to survey reach on the extensions. A lot are very new. Have to check on Metal if that means Metal 4 ML stuff. Bfloat16 I think would be the most mature of the formats  
* JB: And most widely supported?  
* AB: Probably but have to survey.  
* DS: What about more float stuff like nan/inf?  
* DN: Targeting wgsl with nans is a pain point for folks. One of the things, where if you want a nice feature there are a lot of strings. Lot of CTS work. Would occupy a lot of bandwidth to do it. Is attractive. Like the idea of good FP. Should be on the table to assess and weigh. Would liek to see full menu of what's in M3 before deciding to kick it out.  
* JB: What's the sense of how widely true ieee arithmetic is supported?  
* DN: Support is anyone who can do opencl does it already. Might be slower and would be a mode you turn on, but plenty of desktop and mobile would be able to do it. Would lose the low end  
* AB:  May not do it well thought.  
* JB: Right the precision requirements. FMA is in ieee for properly rounded.  
* JB: Before meeting looked through M2 milestone and added link above. If you want, go look, there are 2 pages for WGSL. Lots of stuff that didn't get onto the agenda yet.  
* MOD: In the board, don't see any feature about ray tracing. Given it has a significant difference in performance, is it M4+ or possible in M3. (Some things mentioned during discussion: Acceleration Structure after build can not be assumed to be compatible between drivers and GPU vendors, ray query and AS can be almost completely emulated is it possible we see a “universal” featureless ray tracing (DS answered this would be up to browser vendors as it is a significant undertaking))  
* JB: Do we have other sources of information that folks want that we should look into? What are our best channels of information? Community interaction best source?   
* LM: Get requests for WESL as well, like to think we're creating optionality for the future. Folks want public/privite visibility control, which makes sense for module system.  
* JB: Which folks want for modules  
* LM: Typescript, private by default and export to make public. There is a second level for libraries on what is in [index.js](http://index.js) so can have something marked public in TS but not visible outside the library. The debate we have is 2 or 3 levels, or more. Leaning is we would have 3 levels of visibility. Inside package (library), outside package, or private to module (file).  
* JB: How does it relate to ECMA script modules?  
* LM: 1:1 i think, basically. In general there maybe a few things we might ask, like source maps from last time. Not much we need from the lower levels to enable trying user level features. We're trying to make anything we can conceive to be moveable into browser implementations. Trying to make module system mappable to URLs like ECMAscript. Just landed something so there are no queries involved. Guidance we'd benefit from to keep aligned as a good experiment for what a future version of WGSL could be.  
* JB: Google is structured internally to make sure the WebGPU team is exposed to the demands of other parts of google and partners. Mozilla isn't well setup for that, don't see a lot of requests outside the team. So, WESL, and their interactions and iterations is a big possible source of intelligence for the committed in what folks are interested in, trying to do and suffering from. Think the committee should make sure to ask the WESL folks what they're seeing.   
* JB: Think this will be helpful for choosing an F2F agenda and getting the milestones setup. If there is stuff in M2 that hasn't been on the agenda, please add to the bottom of the doc, it's where I look to make agendas.
