**Chair:** JB  
**Scribes:**  DS, DN  
**Time:** Tuesday **8-9pm** Paris, **2-3pm** Toronto, **11am-noon** Americas/Los Angeles  
   
Note: These are the minutes taken in real-time. The official minutes can be found on [the WebGPU wiki](https://github.com/gpuweb/gpuweb/wiki).  
If you didn't receive a [meet.google.com](http://meet.google.com) invitation and plan on participating, please send **dneto** a Google Apps enabled address and he'll add you.

# Attendance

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

# Announcements/Meta

### Administrivia

* This month’s APAC meeting time has been announced:  
  * WGSL meeting:  
    * **Tuesday, Feb 24 5-6pm** Americas/Los Angeles, **8-9pm** Toronto  
    * **Wednesday Feb 25: 9-10am** Beijing, **2-3am** Paris  
  * API meeting:  
    * **Wednesday, Feb 25 5-6pm** Americas/Los Angeles, **8-9pm** Toronto  
    * **Thursday, Feb 26: 9-10am** Beijing, **2-3am** Paris

# Timebox (until XX:20)

## wgsl: Sketch design for arrays of buffer-bindings [\#2105](https://github.com/gpuweb/gpuweb/issues/2105)

* JB: I'd like the committee to decide whether this is subsumed by bindless and can be closed.  
* (Corentin, offline): this is technically possible to support without bindless and a functionality regression compared to WebGL (at least for textures / samplers, not sure for buffers).  
* (dneto, offline): I think we should revisit this after bindless. Bindless is a higher priority: it offers greater functionality and I think is preferrable.  
* DN: Filed as a stake in the ground to have folks start thinking. Lower priority then bindless. If folks have bindless they'll use that first. Think bindless is more important to work on first. Think the strongest argument for this is the notion that it's a regression from webgl  
* JB: Given the bindless timelines, does it make sense for M3? Mozilla would like this in M3  
* DN: Sounds good  
* JB: Resolved, move to M3

## Applying blend\_src to function parameters and return types? [\#5552](https://github.com/gpuweb/gpuweb/issues/5552)

* DN (offline): Probably missing a clause about where such attributes have effect.  (I posted a longer comment on the issue). Suggest considering this an editorial fix.  
* JB: Case where spec language is odd, sounds like you can attach attribute on return type which is not true, must be on struct member. Struct could be used as a return type but that's not what hte spec says. DN took a look, I believe we can treat as editorial?  
* DN: Believe so. Did a better job with builtin inputs/outputs. From someone looking up an attribute there is no indication that it has no effect in a bunch of places. Was looking for a phrase no-effect as there are a few other things like this. Think this is editorial and we understand where it has an effect. Blendsrc is special because it's a pair and has to be 2 struct members, so more blatant.  
* JB: Resolved editorial.

## Remove the need to hard-code texel format for texture\_storage\_2d in shaders [\#4298](https://github.com/gpuweb/gpuweb/issues/4298)

* JB: I'd like the committee to decide which of these is more important to WebGPU:  
  * Being able to include formatless storage in `"core-features-and-limits"`, making it a core feature of WebGPU, not a new optional feature  
  * Implementations' ability to generate code at module creation time, even when the backend doesn't support formatless storage  
* JB: If Safari is the only browser generating code at module creation time, and Metal always supports formatless storage, then we can just add it to core  
* (dneto, offline): I’m willing to take on the work for doing additional compilation at pipeline-creation time.  I think the targets that will need it are the trailing end.   
  * Question: what is the impact on Compat?  If it’s another case of sometimes having to compile at pipeline creation time then that’s fine.  
* JB: KN brought up that this oculd be part of core and not optional if we require implementations to generate code at pipeline creation time when they are not able to support formatless storage. The only cases where that happens is vulkan. The two implementations that target vulkan, Dawn and WGPU, both gen code at pipeline creation time. Metal can always do formatless storage I believe. Is that correct?  
* MW: I believe so.  
* JB: Seems fine to add to core and use polyfill.  
* DN: Comfortable with that because the targets that don't support are trailing edge and over time will die out. The perf hit you get from doing the compilation late will disappear  over time.  
* AB: Everyone who supports bindless will support formatless read/write.  
* JB: How does this relate to bindless?  
* AB: You own't know how to set the formats for those because you won't know which indices to set them on as they're accessed. If we want this to play nicely with bindless then they have to be supported. Anywhere supporting bindless must support formatless storage textures.  
* JB: Thought we had an operation that fetched at an index and did a runtime type check on that fetch and was allowed to say no, the entry is dead or not what you asked for so while this relates to those accessing instructions have to know, it doesn't effect it otherwise.  
* AB: How do you know what format to put there from the bindgroup. You're going to go through every format and have a big switch statement? Which of these things is it, I have to check the format and then access the correct default. Feel like you really need these to work together to be reasonable.  
* MW: Does this have implications with auto generated bind group layouts for instance the bind group needs to determine which texture format is used for the bind group?  
* JB: Can only do the polyfill if the user provided hte bindgroup layout. We'd have to know. You can't use auto with formatless storage textures.  
* DN: To understand, from teh user perspective, using convenience of auto they have to spell out the storage texture formats in the shaders?  
* JB: Yes, I think so  
* DN: If they want the flexibility of not hardcoding in the shader then they have to do the extra work on the API side.  
* JB: How does that work in practice. Give module and it compiles, build pipeline with entry point from that module and it fails? We get a validation error at pipeline creation time?  
* AB: Or it defaults and a validation error when you try to bind to it. This doesn't match to what the layout says later for the bindgroup. Unless certain formats are compatible. Like rgba32 is compatible with the fewer channel formats and things could work. Probably it would be  validation error. Don't think auto does validation failure and later on you get it when you bind.  
* JB: Think the idea of having pipeline layout in the API is you check if it's the same layout. We don't have a complicated sense of equality. Either equal or not.  
* AB: On sampling textures there is a lot more give. Is it filterable or unfilterable. So, sampling you get more flexibility. Been a while since I read storage, be surprised if they were too.  
* JB: So for sake of this meeting, sounds like generating code at pipeline creation is not really a concern for the committee but it sounds liek the proposal needs further consideration: interaction with bindless, and auto-bind layouts. Need to make sure the proposal notes there is new validation required around auto layouts  
* AB: THat validation already exists but don't know fi the auto layout algorithm selects a format since it's not possible to select. If anything, the algorithm would pick a default format. The auto layout algorithm needs updating to support this  
* JB: So, not validation, but hte auto layout algorithm  
* AB: To the point it might be unusable  
* JB: From these hundreds for formats how does it pick the default  
* AB: Exactly, would have to research to see if there is one that's compatible. Under the hood it maybe that way but have never considered it. API Could maybe give a default but doenst' seem perfectly usable.   
* JB: Being able to identify a popular default is not the same as things people will generally use.  
* AB: Similar problem exists which is why we are trying to add explicitly bindgroup layout parameters.  
* JB: Good to chew on. Sounds like more work is needed for the proposed change.

# Discussions

## Proposal for explicit binding layout parameters [\#5353](https://github.com/gpuweb/gpuweb/issues/5353)

* DS: It was requested last time, how would we convert from SPIR-V to these stricter WGSL conditions. My comment lays out some ideas for how we might convert from SPIR-V to WGSL that would handle about 80% of inputs, although not all. This was one of the concerns with the explicit bind group layout parameters. The comment suggests how one might do the conversion.  
* DS: I didn’t think it was appropriate to include it directly in the proposal, but I wanted to get it down somewhere for the benefit of people working on conversion code.  
* AB: It also came up that this is already a problem for people converting from SPIR-V to WGSL around filterability. Unity raised this with us, that there’s no good way to pass that information around.  
* JB: Doesn’t this make sense to put in the proposal doc? I thought that’s where we put pragmatic / implementation concerns  
* DN: It’s non-normative, but that’s the way we’ve done that in the past.  
* DS: Okay, I’ll put it in the proposal.  
* DS: This is the big outstanding question for conversions in general, so hopefully these notes allay those concerns somewhat.  
* JB: Bindless depends on this?  
* DS: Yes \- in Vulkan if you use the wrong combinations then it’s undefined what happens. So we need this information to safely convert, at least for Vulkan.  
* JB: We had discussed offline that SPIR-V can express more, but Vulkan has additional requirements that are unchecked. WGSL requires the checks, and must express them somehow, and that’s where the additional inference is required when converting from Vulkan SPIR-V to WGSL.  
* JB: What other discussions need to be resolved.  
* DS: sub-issues of \#5353  
* JB: We have an all-encompassing issue to cover all of bindless, and then a smaller subset  
* DS: 4952 is not needed for bindless (it’s for auto-layouts). The others are all needed for bindless.   
* DS: We should be able to resolve the issue whether the ‘unknown’ option is spellable.  
* JB: All of this is required for bindless, and it seems to be concrete and not too large.  Seems to make sense to prioritize these issues.  
* DS: Yes.  
* JB: Speaking as mozilla, we would like to put off the items not-required-for-bindless to M3.  Prioritize only the bindless part.   
* DS: That’s fine with us.

## \[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* This covers both:  
  * [`buffer-view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/buffer-view.md)  
  * [`reinterpret_view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/reinterpret_view.md)  
*  JB: Been talking about this for a while, had 2 competing proposals, bufferView vs reinterpret  
* AB: There are 3 alternative ways to do the same thing. Want to talk about ways committee would prefer and what it would take to settle on a path. Would like to hear preferences, we've talked internally but would like to hear Mozilla and Apple opinions. Maybe would be good to put all in one doc, can do that if desired. ReintepretView has summary of internal discussions of each pro/con of the proposals and what you're getting out of them. Would be nice to find a path forward and decide to focus on one.  
* JB: Mozilla is not prepared to talk about this yet. Our inclination so far has been towards the reintepretView proposal because it seems like that is exposing to users what we're really doing anyway and it gives them the flexibility we can offer them. If we've already basically conceded so much that folks can see it's an array of vec4u then why not have a feature which lets them take advantage of that world? But, we haven't had time to work through the detailed implications of this.  
* MW: Apple has a slight preference to reinterpretView, as JB says it exposes what's occurring in the backend.  
* AB: The reinterprtView is 2 things right now, either reinterpet or view. Of those two which is the preference. Other things worth noting, users push to vec4u, but implementations don't just do vec4u, it's not as straight forward else you mess up stores. So, have to be more careful then what the user is writing.  
* JB: Resolution is that Mozilla and Apple need more time before we can agree. General direction of reintepret or view seems more like what we want to have.  
* DN: Been iterating internally, surprised to hear more favour for bufferView. Hard to express why until you've meditated on teh proposal. Have drawn a small chart and will strive to post it. Need to see the cons of each one of them.  
* JB: Would be valuable to have a nice post explaining the details.  
* DN: Alan has put it in words in the discussion section, but I see things as a chart. Another way of looking at those points may help understand why I maybe leaning.  
* AB: The 5556 has some issues for choosing between the two  
* DS: The thing pushing me to buffer view is bytes vs elements. Seems weird that you have to offset using bytes with view instead of elements.  
* AB: bufferview includes masking to make sure dynamic alignment works.  
* JB: So, in conclusion, based on what we've understood so far Apple and Mozilla favour reinterpretView but don't think we're ready to close this issue.  
* DN: Will post something on the issue.  
* JB: We will set aside time to get a good grip on this. 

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