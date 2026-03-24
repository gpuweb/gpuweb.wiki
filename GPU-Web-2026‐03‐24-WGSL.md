**Chair:** JB  
**Scribes:** ds  

# Attendance

* Google  
  * **dan sinclair**  
  * **David Neto**  
  * **James Price**  
  * **Natalie Chouinard**  
  * **Peter McNeeley**  
  * **Ryan Harrison**  
* Mozilla  
  * **Jim Blandy**  
* **Mehmet Oguz Derin**  

# Timebox (until XX:20)

## \[subgroup-matrix\] Consider improving flag for memory layout on load/store [\#5579](https://github.com/gpuweb/gpuweb/issues/5579)

* JP: currently proposal for load/store one param specifies the memory layout, row or column major. In proposal it's a bool true/false. Hard to read/write. Think we should change it, few different options, could use named constants which we don't yet thave in WGSl but have discussed. Could add a proper enum for it which we also don't have in WGSL. Maybe a nice way to do it but more work. Or differently named overloads subgroupMatrixLoadRowMajor, etc. DN also mentioned it could be a template param to subgroupMatrixLoad to say the same thing. Dont' think we have a consensus on which option we prefer at this point  
* DN: We do have predeclared enumerants for access mode, address space and texel format. But we only use those in template argument positions. Don't need to add the feature to declare new enumerants, we just have a new predeclared one which is row\_major/column\_major  
* JB: Does this need to be dynamic? Something people can choose at runtime? I forgot what the type of buffer is, it's one that has to be subgroup matrix?  
* JP: No loading from a flat array of data.  
* JB: First impulse is type of buffer should be saying the layout, but if the proposal opted not to introduce new types for these matrices that would be a bit of a change. Is there a reason the proposal doesn' thave types?  
* JP: There are subgroup matrix types, but the data you're loading from/storing too doesnt' use those types  
* JB: Types only refer to tyings in registered, not stored. Is it bad idea to have type for the stored values?  
* DN: Think you're dynamically slurping data from things that usually come as opaque blobs of tensors and you iterate over and chop up. Think it's over-constraining to set the type  
* JB: Right you're breaking a thing up over blocks and that could depend on subgroup size and the data comes in and is what is it is. If we don't have to select dynamically, then template param?  
* JP: It could be, it's what DN suggested right before meeting  
* DN: Essentially same as changing name of function  
* JB: Yes, just a little neater/cleaner. Only suggestive, not substantive. Proposal seems like clarifying this would be nice. Everyone hates booleans, always have to lookup what they mean. Names are good. Enums seems like a large step. Options 2, 3 and unstated 4 would be the best.  
* DN: Just thinking about dynamic, intuition is you're doing loops to do the work and loops will proceed in a physically informed way. If you're incrementing x or y is coupled to row vs column major. So, don't think in the same set of static code you would not change dynamically  
* JB: Has to match loop it's in  
* DN: Comfortable as new names or template param  
* JP: In proposal where it's a bool it's required to be a const expression due to one of the backends. Needed to be done for code-gen purposes.  
* DS: Template param seems like a nice compromise to an explosion of function names  
* JB: Exactly. Sounds like ready for a proposal  
* JP: JB You said 2,3 and 4 but enums too far. But 2is enums.   
* JB: Oh, 1 is constants for true/false, 2 is separate type. I meant 3 or 4  
* JP: But not 1, not named constants.  
* DS: Named constants seems like a hack  
* **Resolution: Send PR, template parameters.**

## \[buffer-view\] Which address spaces should allow buffers? [\#5605](https://github.com/gpuweb/gpuweb/issues/5605)

* JB: The most controversial was immediate, and clear that doesn't make sense. Remaining was workgroup, did we want to allow that? Uniform and storage seems clear cut.  
* DN: I think they should be in workgroup, there is precedent. When original NV coop matrix thing went in they added a feature for workgroup reinterpreting the type (this feature looking at storage through different types). This was a fast way to load data and use in a different modality. Effectively a backdoor to this thing. Think there is a strong use case for workgroup. In the original comment in issue, " we either support all or subset where subset is uniform, storage, workgroup" where all would extend to "function and private".  
* JB: So you would have a buffer in a local variable.  
* DN: Seems a bit exotic.  
* JB: Can always add later, can't take away. For private, seems surprising. Two roles this plays, one in slicing and dicing storage buffers, the bindless angle. Then the reinterpretation angle which is what NV wanted with the workgroup address space.Only the reinterpretation angle makes sense for private/function.  
* DN: Strongest case is for view you pass around spans and slices nad it's generic and you don't care about the address space. Want to qsort on array in private, still a useful thing to have. In order to do that I'd have to declare a private buffer  
* JB: What would GPUs do with a function like buffer thing, they'd statically lay it out based on the call graph?  
* DN: Probably devolves to thread specific module scoped variables.  
* JB: Exactly, so is this a footgun, are we encouraging to write things that eats all memory  
* DN: If you have a kb probably in for a bad experience  
* JB: Seems like it could encourage bad things and if we don't have a good usecase, like a skilled author would find valuable.  
* DS: Think we should skip function/private until we have a request, can add later  
* DN: It's a language extension so we can slip it back in later  
* **Resolution, uniform, storage and workgroup yes, immediate, function and private no**

## \[buffer-view\] Atomics in buffers [\#5606](https://github.com/gpuweb/gpuweb/issues/5606)

* AB: this is mostly for tracking the issue on MSL with atomic types. Is there some way to (safely) use an aliased resource so we could have a view as u32s and a view as atomic\<u32\>s?  
* JB: Don't know if we can do anything, don't need to resolve today. Are we agreed we want to punt until after bindless or M3?  
* DN: Yes, asked AB to log this as it comes up, it seems odd, but not something we can do. Wanted a bug to track for when MSL gains the ability to do this. Don't want to push system software too far past it's usual testing. Specifically asked if you could use aliased which you probably could but may also be violating some requirement deep in the stack. Just wanted to bug so we could show we did our homework.  
* JB: **Resolution M3+**

# Discussions

## \[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* JB: sounds like pretty much at conscience for bufferView and bufferArrayView. Looks nice with byte size and it computes dynamically the runtime sized type. Notes we had were almost editorial. Think there might be a problem with some bounds check arithmetic for bufferArrayView bounds checks. Needs to be filed as an issue on github. One thing is looking at the minimum binding size, do we agree it should be a shader creation error if the size is constant or override constant that is smaller then the minimum size of the type.  
* DN: I think it should be an error. Trying to get at is that the array always has one element so we can clamp on indices as we've had trouble with predication.  
* JB: That seemed to be missing. Also seemed that the min-binding size analysis ignored size for fixed-footprint types unnecessarily. Our goal is to always ensure we can make a valid pointer by pointing to the start of the buffer. Always want that option to point to the beginning of the buffer if you ask for something that doesn't fit. So anything that doesn't permit that is a bug that should be fixed.  
* DN: If i have a type with a large alignment requirement but then give an offset which doesn't offset, we may change the effective offset to be smaller to satisfy alignment. Eg. Have big buffer with 16 alignment and give offset of 12 then it will round down to 0 in order to get a 16 size chunk. It's the start of the original buffer is always fair game for an invalid pointer, not the offset given. A buffer view at a given offset may get a pointer at a lower offset.  
* JB: Yea, we're going to check as much as we can statically, if it gets as far as dynamic then we round down. Does the alias analysis still apply? Now that we have buffers and views we can have aliasing all over the place. The purpose to have this is subdividing buffers. if we restrict passing the same root identifier from a buffer view then it's like it can't be used. I assume a function can take 2 ptrs to data from the same buffer, but didn't see any language that opted out of alias analysis.   
* DN: Issue \#5501 is filed and we had a discussion in Feb.  
* JB: No changes have been made as a result of this  
* DN: Yes.  
* JB: Then this needs to be resolved in the proposal  
* JP: One possibility is a separate language feature which removes alias analysis and then it becomes unnecessary for this?  
* JB: What about unrestricted pointer extension?  
* JP: Yes, AB points out that we've done the transforms already that mitigate the aliasing issues  
* JB: If we added to unrestricted pointer parameters that it also turns off alias analysis? ….  
* DN: Hmm  
* JP: yea? Have to think more about any potential issues.  
* DN: Could see you still code-gening a pattern that is faulty on the underlying platform even though you've satisfied unrestricted? Maybe, no, worried about workgroup in HLSL and to make that work we sink everything. The alias is about finding originating variable and if you trace back through the buffer view to the original buffer you're still talking about the same originating variable and that's the bad case?  
* JB: I think it' makes the whole proposal useless. I think slice and dice requires killing alias analysis.  
* DN: Yea, and we're promising to map to the safe underlying thing. AB was writing on the issue that it could be treated as a separate language feature. Now we have flexible aliasing or unrestricted aliasing and then make buffer view proposal depend on that proposal  
* JP: Doesn't need to be a hard dep, it's useable without it  
* JB: As long as you don't want to subdivide  
* JP: There is no spec dependency between the two features  
* JB: So, treat unrestricted aliasing as a separate issue and not talk about it in buffer view? So we'll get bufferView in spec in a way that doesn't match how we want to use it until we get this unrestricted aliasing?  
* DN: Yea, almost seems like it's part of the bindless package.  
* JB: Seems odd to land this until we have relaxed the aliasing requirements. Think we need language someplace that says what we're doing.  
* DN: Yup. Lets call it a new language feature and try to land it same-time ish or earlier.  
* JB: So think we should try to land buffer view in spec in a state where it can't be used for slice/dice?  
* DN: Yes? Formally they're uncoupling  
* JP: As long as we have consensus to do uncoupling. We don't do these transforms on the Metal backend because they're unnecessary. So, in theory WebKit doesn't do this now. So, todo this WebKit will need to do more work then they do now  
* JB: Does MSL restrict aliasing the same as WGSL? I thought it was C++ pointers that could alias and you can do what you want as long as you don't run afoul of type based aliasing.  
* JP: … yes  
* JB: Does Safari need to do work to do unrestricted alising? The idea is on metal it's a char\* and the bufferview and arrayView are casts from char\* to other types which is fine for type based aliasing rules. I don't know of other MSL requirements placed on pointers for aliasing. Don't see what the additional work for Safari is.  
* DN: Just found a sentence which implies that if you're passing arguments in a shader you can assume they are non-aliased.  
* JP: Yea, that  
* JB: In the MSL spec?  
* DN: Yes, not phrased that way though, page 116 of the latest version 5.2 Function Arguments and Variables.  … \<reading of spec\> … There are a lot of negatives in the statement. Don't know if that scopes to program scoped declared variables or metal 3.2 or …  
* JP: Isnt' it a cpp thing? Doesn't it assume no aliasing by default?  
* JB: No  
* PM: No, that's why you have restrict  
* JP: Something about alising  
* PM: If the types are different  
* JB: That's type based aliasing. There is an escape hatch for that `char*`. We'd codegen as char\* and it would just work.  
* DN: Only on 12 of 29 references to alias ….  
* DS: Sounds like getting a proposal to remove the aliasing restriction is the next step then we can review it from the Metal perspective in meeting  
* JB: Seems this paragraph in MSL spec is something we want to make sure Safari is ok with the long term plan. We can separate them for technical reasons but if there is no forward path to having buffer subdivision work this way then we have a serious problem. Raises the question, how does bindless work on metal. What are they doing?  
* DN: Argument buffers. This is about direct arguments to kernel functions and that maybe a different thing.  
* JB: So, have argument buffer with lots of different elements which are different buffers and they'd be serparet e buffers in different buffers.  
* DN: Argument buffer contains pointer to different buffers.  
* JB: Right, but even though dynamically out of buffer they're separate elements. Really want to want to see what MW things.  
* MOD: The casting happens by type, for the buffers i understand bufferview fixes a practical thing, in the future is it possible a type is constructed for a buffer that takes an offset and a pointer that returns the buffer type?  Where the arguments are pointer instead of buffer  
* DS: That’s the reinterpret proposal. That is more complex than buffer\_view. we don’t plan to do reinterpret; it’s more than what we needed.  
* **DS: Resolution, we create new proposal for alias thing. We continue with buffer view proposal as is. We just don't land buffer view until we at least have confirmation that alias proposal is possible and sufficient. Then treat them separately.**

## Other bufferview Things

* JB: Right now, only way to have runtime-sized array is at end of Struct and that struct must be the type of the struct. Once we start passing the length i think we can lift that restriction but that's a separate question from what we're doing here. Does that sound right  
* DS: Yes  
* JB: Mostly editorial question about min-binding size