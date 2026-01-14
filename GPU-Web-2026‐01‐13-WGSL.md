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
  * **Teodor Tanasoaia**
* WESL
  * **Lee Mighdoll**
  * **Stefan Brandmair (Stefnotch)**
* **Charlotte McElwain**

# 📢 Announcements/Meta

### Administrivia

* We will have an Asia-Pacific timed meeting at the end of this month:  
  * **Tuesday, Jan 27: 5-6pm** Americas/Los Angeles, **8-9pm** Toronto, **2-3am** Paris  
  * **Wednesday, Jan 28: 9-10am** Beijing

### FYIs and notable offline merges

* uniformity analysis: desugar module-scope variables as if they are declared inside the entry point and passed down as parameters [\#5445](https://github.com/gpuweb/gpuweb/issues/5445)  
  * The committee approved this change last week pending Apple’s agreement; Apple has commented on GitHub in favor, so this is approved  
* Allow lets of textures and samplers [\#5389](https://github.com/gpuweb/gpuweb/pull/5389)  
* Normalize proposal headers, generate proposal index [\#5490](https://github.com/gpuweb/gpuweb/pull/5490)

# ⏳Timebox (until XX:45)

## \[buffer-view\] Extent of reinterpretation permitted [\#5409](https://github.com/gpuweb/gpuweb/issues/5409)

* AB: when first discussed, question raised of 1\) proposal limits no chained buffer view calls, only one interpretation before getting the type. Was suggestion to allow everwhere. This issue is what do folks want in terms of reinterpretation. Original thought was get enough functionality with just one. Don't know if you need to view a buffer as sub-buffer and then view that as a sub-sub-buffer. Wasn't sure if there was a big call for it. There is a potential for hitting more alignment bugs. Have been prototyping internally when combined with 5411 there is an example in the comments that came up and I don't know what the answer is with a sized buffer to smaller sized to unsized then calling length. What does length return? Proposal says it returns the buffer size if it's unsized. If it's a sized buffer it returns the size. So, the user might want the smallest size to be returned. So, the proposal isnt' sure what's defined here. In the prototype we end up missing the middle/smaller size based on the way it works, we could change it, but that's how it worked. Think it's up in the air as to what it should do. Do we want to limit to a single buffer call, how does it interact with changing sizes or do we want to make this more open to do on any pointer type.  
* JB: The bufferLength question is interesting. In the example, returning 128 means f2 argument p, we say it's type is a pointer to a 64-byte buffer, but actually the value has a secret history that relates to where it was originally derived from and that becomes visible to f3. That's a little surprising, seems when f2 gets the 64-byte buffer and the type is 64-bytes then the behaviour should be as a 64-byte buffer and f3 should not be able to reach outside the abstraction it's been given and see larger truths. The user could express by omitting the middle types. If they want that capability they could say so in the types by omitting the types  
* AB: So, youre suggesting f2 and f3 would both be 64  
* JB: Yes. So, the param p pointers are fat pointers. they carry around the offset and the length with them.  
* AB: That's one way to think of it. Not putting in an implementation requirement but thats one way.  
* JB: Natural in rust because we have fat pointers that work out well. When you have a pointer to a slice, the slice is unsized. A type who's values dont' all have the same size. When you make a pointer it becomes a fat pointer and includes the size. THe runtime value has to pickup what the type has erased. When you erase the size from the type the length moves into it and it works out in runtime. Think it's a well-explored context. I think you'd have to make the pointers fat and it works out well.  
* AB: I imagine most users would expect 64 in f3, so inclined to go that way.  
* JB: What do you think of the alignment idea?  
* AB: First question, do we watn to allow bufferView on any pointer or just buffers? Is there value there?  
* JB: The thing with p3 and taking a f32 and getting a vec4u pointer seems bogus. When you know hte size of the pointer you should not be able to enlarge it. What that means is the pointer is being used in a way which only makes sense if you know other stuff around the pointer. If that's what you're doing you should say that in the type and pass a struct pointer. Hard to see a legitimate use for a f32 pointer and using for something larger. At worst if someone needs to do that, pass around the buffer pointer and offset. Not preventing folks from getting things done, but catch doing weird stuff  
* AB: That's a common opencl pattern. You'll get alignment warnings, where if you just pass f32's but read vec4's out of it. Don't know if they change them to unsigned, but have seen this  
* JB: So, they pass teh small and read as the big thing?  
* AB: As a buffer arg to the kernel, here is a pointer to f32  
* JB: That comes from c pointer arithmetic. I understand why c works that way but those are types where the type does not tell the whole story. Have pointer, but actually a bigger thing and the type doesn't tell the language what you're doing. It's not a feature it's a bug.  
* DN: Agree it's bad  
* JB: Everytime someone passes a c-pointer you have to pass the size, or know the size. Just put it in the type. I would say taht people wanting to reinterpret things, that's fine, if you're reaching out sdie teh type, that's weird. We should give them types that say what they mean.  
* AB: Take away, if we allow in general, we'd restrict what we allow but you'd be ok with a buffer being re-interpreted in anyway if it's opaque. Question, should we allow in general or just opaque buffer  
* JB: YOu can always pass the buffer and offset. We aren't preventing them from doing anything. The way it feels is that the size of the thing is something we should not let folks expand but if folks reinterpret the contents within the identified bounds is something that people will want to do. That's something where you're goign to make folks unhappy if you prevent them from saying it. The compromise in my mind is we restrict the size but allow changing the type within that size. Will admit i've never used this api or written code with it so speaking beyond my knowledge but that's my gut feeling  
* AB: My thought was, you can already do all this with the basic functions do we want to amke it simple and easy to understand or is this unnecessary complexity. Could just create two buffer views at the same offset. Less checking where it could appear. Not sure if it's a good argument. Because I think you can have all the functionality with the reduced set (reinterprting from base) that's why i made the original proposal, I like the limitation.  
* DN: Just thought, the alignemtn requirements on the api side, so take a buffer and re-interpret as a 16-byte alignment requirement that has to reflect ot api side to validate the slice of a largetallocation offset satisfies the alignment requirements for all re-interpretations inside the shsaders. Proposal doesn't mention but I think we need that rule. That says to me, if we have that restriction, then allowing buffer view reinterpretation all over the place then this expands the number of places we have to check for this.  
* AB: Not with Jims restriction  
* JP: Not if you're getting smaller  
* DN: Ok, so they are decoupled  
* JB: You're getting smaller and more aligned. If you're trying to keep things neat then just hte pointer ops work fine and you dont' need buffer view calls. Would be fine with having buffer view only take pointers to buffers.  
* DS: if we restrict that way now, we can loosen it in the future.  
* JP: To open the worm can, if we did allow reinterpreation of an arbitrary pointer, then whats the point of buffer, We don't need the buffer we just have reinterpret cast with some restrictions. Isnt' that simpler and easier for developers instead of having a new buffer concept. If we loosen in the future hwen do you use buffer and when reinterpretation? Don't know if we should do it but nice to give users what they are familiar with  
* JB: So, just let folks make pointers  
* JP: Right, we make a fat pointer with offset, if we have to do that anyway then we have reintrepret case with the restriction that alignment gets smaller and stricter  
* JB: Had a similar discussion internally. That's a drastic departure, almost a completing proposal and would like to explore.  
* DN: The current has an unsized buffer aand we can get the byte size out and we could emulate that? Are all the use cases covered?  
* JB: Can't we have pointers to runtime sized arrays?  
* DN: Yes. All this assumes, and i think it's true, that going through that abstraction is not performance impacting and it's how we compile HLSL so i think it's true. So, even if we end up having a array of the tiniest things then having a load of what the user thinks of as a vec4u would be fast enough  
* JB: Side question, surprised by the desugar fo typed things to u32. The fact that the type has an alignment restriction more then 4 then seems there is an instruction which has or is faster with a 16-byte alignment. Then we can't do this desugar without perf impact  
* AB: Not entirely true. Depends on the language. You can tell something is a larger aligned load by just doing it with a larger alignment then tell the driver which does to coalesce things together. Can only do it on the first byte of the vector  
* JB: So you're counting on the driver taking 4 consecutive load instructions with alignment annotation and depending on the driver doing the single fat fetch?  
* DN: Have a memory that LLVM does this for you, maybe, or maybe just an older compiler. Seen code which does this and wishing away all sorts of memory model assumptions but we have a relaxed memory model  
* AB: Possible we aren't giving spir-v all the needed info, but htat's a bug. Taking HLSL a byte address buffe,r you'd do a load4 and it's a 16-byte load. HLSL 2021 does templated load/store. If we can upgrade hlsl we don't have to break down struct/array and they'll handle it. SPIR-V has untyped pointers once you get enough driver support. MSL is like c++  
* JB: No-one has done the measurement of the perf impact of that transformation. No-one has ever verified that breaking up ….  
* AB: We have incidentally/tangentially. OpenCL does this in CLSPV as spirv doesn't represent it. We see kernels on par with native kernels which do reinterpretation and break down to other types. Memory is so expensive that drivers do spend a lot of time to make more efficient  
* DN: D3d12 DXIL is scalarized. So loads/stores are already broken apart  
* JB: Those two points suggest … ok. In terms of 5409, resolution that we do not need to re-interpret non-buffer pointers with the understanding we may make a different proposal.  
* JP: If we do bufferView we should do it without reinterpretation, because there is no point do doing buffer if we do the reinterpretation.

## \[buffer-view\] Settle on minimum binding size requirements [\#5410](https://github.com/gpuweb/gpuweb/issues/5410)

* AB: This might be better in API meeting because we dont' usually talk about min-sizes. Don't think I can capture CWs argument but if it's a sized buffer … if it's unsized is there some size we should guarantee and say it isnt' less then this. Talked about reflecting alignment, could also reflect maximila sized things that is interpreted along the way or loaded or stored if we wanted too. THen say that's what the min is. Make it a big struct with align 64 and then say at least a 64-byte buffer.  
* JP: Think we should at least do for robustness. Want to clamp and need to know the buffer is big enough to hold one thing. Real question, do we take the offset into account if it's constant?  
* JB: Seems fragile that we're reaching in to do inference and before we do inference maybe the type should just say it. The end could be not the size, but the min-size.  
* AB: So no unsized buffer, all sized  
* JB: You'd have to have the unsized buffer  
* AB: NOt clear on the proposal, buffers have end as specified but buffer length on some returns that end  
* JB: To get a min for a buffer with no end seems like we'd have to do an analysis like sketched where we track through and find each values usages and infer what the min type is going to be. So, that makes ense right, because you want to produce something and need space for at least one value. But we need to know what type that value is going to be in order to know the min.  
* AB: And it's basically imposisslbe in bindless because you're going to grab an index which is a runtime value, don't know what to reflect. Can't reflect anything. Has to be a base size you attach. JP proposed you have to have something reflected depending on type of robustness. Buffer has 4 bytes nad trying to get 16 we call that a bad pointer and don't have to load/store. We may be but it isnt' required.  
* JP: You could predicate  
* AB: Or just delete loads/stoers if you're sure it's out of bounds.  
* JB: How does buffer view behave if offset is off end of buffer  
* AB: Says it returns a memory reflect  
* JB: What does that mean?  
* AB: For us we inject clamping. We added a check in robustness of what you can return  
* JB: But if only clamp you permit the access and if the offset is off the end ..  
* JP You have to clamp the offset as well  
* JB: So you clamp the pointer into the buffer, so you get a ref to the last few bytes of the buffer  
* AB: And a way to play with the alignment value.  
* JB: Make sure you have enough bytes to make the access to be safe then round back to the alignment so you have a bogus pointer but safe to load/store.  
* JP: For what it's worth, the subgroup matrix proposal has exactly the same issue with it's load/store as it takes an offset and the stride for row/column is unknown. Showed perf stats at f2f if you have to predicate on how much worse perf gets and we'd have the same perf cliff here  
* AB; Then bindless always has perf cliffs  
* JP: Then for bindless you reflect the maximum of any buffer view type ever derived front hat bindless variable. Then you know regardless of the index it's bigg enough for at least one.  
* AB: Alignment is ok, but size could be tricky  
* JB: What if buffer had 2params size in bytes and type that was larger then any element type you were going to cast it too. Then the bufferView says ok you're taking buffer and offset and going to reinterpret as a pointer but hte pointer type has to be smaller then the type attached to the buffer. Not conceptutally clean, but any way to do it at all. Then just look at the buffer type and determin the min binding size then know you can always make it safe to access  
* DN: Adds redundancy but makes it more apparent what went wrong. We would reject a projgram where you violate that promise  
* JB: Have to talk about things that they dont' care about  
* JP: For bindless we have to create a default slot for any out of bounds access, if we make the default large enough for any access, then you can do the check when you create teh bufferView and if it's too large for a slot you punt to hte default. But that doesn't work because if you access in bounds of the buffer view you don't get the right data .So, scratch taht.  
* AB: If you have to add all this info, are you gaining anything. Part of the niceness was the opaque-ness so do we want to just reinterpret.  
* AB: For bindless there is a bunch of collecting which has to get done and for reinterpret cast you'd always have to make sure the largest type is in the base pointers, or it's only an alignment restriction and you can go to a bigger type. I can go bigger and the clamping doesn't necessarily work. I've going to a bigger type off the end of the buffer.  
* JB: Interested in exploring the reinterpretation path. Do we know whether, we'll have alisaing pointers because we can just call bufferView twice to get 2 pointers to the same thing. WGSL spec has alias analysis already trying to prevent this from happening. Assumed that was for platform requirements. Are we somehow escaping those requirements with bufferview  
* AB: YOu'd just as the base buffer and then split your pointers if you don't want to change rules. If we change rules we'd just internally not make the pointers and remove the restriction  
* JB: We're making our own pointers and whatever the platform rules are doen't effect us  
* DN: That's \#5501

## \[buffer-view\] Function parameter matching relaxations [\#5411](https://github.com/gpuweb/gpuweb/issues/5411)

* JB: Sounds like everyone is in favour. Only thing given cause is when people argue about program languages they argue about conversion rules. Talk about, worry about, get in their way, implementations get wrong. Adding more to that table makes me nervous but with that said, don't see any problems here. Think it makes sense.  
* DN: And we captured the decision we have narrowing sizes only.  
* JB: Treat this as resolved.

# 🚗 Demos (XX:45)

## Lee Mighdoll: WESL testing harness, based on node/Dawn

Slides: [2016-01-13-wgsl-test-slides.pdf](https://github.com/user-attachments/files/24602933/2016-01-13-wgsl-test-slides.pdf)
