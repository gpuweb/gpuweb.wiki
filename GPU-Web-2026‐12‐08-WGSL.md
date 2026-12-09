**Chair:** JB
<br>**Scribes:** ds
<br>**Time:** **8-9pm** Paris, **2-3pm** Toronto, **11am-noon** Americas/Los Angeles

# Attendance

* Apple
  * Mike Wyrzykowski
* Google
  * Alan Baker
  * dan sinclair
  * David Neto
  * James Price
  * Natalie Chouinard
  * Ryan Harrison
* Microsoft
  * Rafael Cintron
* Mozilla
  * Jim Blandy
  * Teodor Tanasoaia
* WESL
  * Stefan Brandmair (Stefnotch)
* W3C
  * Bert Bos
* Mehmet Oguz Derin

# Announcements/Meta

### Administrivia

* W3C’s Bert Bos has joined us today\!
  * BB: WebGPU needs a new charter, so I’ll help you put one together
* Corentin (offline): Firefox, WebKit, please do not ship fragment\_depth, it has issues that need to be worked out in the group. (see [https\://github.com/gpuweb/gpuweb/issues/11114](https://github.com/gpuweb/gpuweb/issues/11114))

### FYIs and notable offline merges

* \[hdr\] Migrate to common canvas tone mapping types. [\#11105](https://github.com/gpuweb/gpuweb/pull/11105)
* \[subgroup-matrix\] Add bfloat16 and fp8 types [\#11093](https://github.com/gpuweb/gpuweb/pull/11093) (added to the proposal doc)
* many editorial fixes

# Timebox (until XX:30)

## [\[subgroup-matrix\] Change the type naming? · \#11096](https://github.com/gpuweb/gpuweb/issues/11096)

* AB: Came up after F2F when discussing future directions for subgroup-matrix. Question came up, do we want to change the name earlier in development to be more generic and a bit more useful. No internal consensus. Scope is baked into the name, type/kind is baked into the name. Could be possible to make more generic, change name and add template params. Sparked discussion to see how others felt
* JB: Mozilla really liked the more templated version. There is 1 thing here, a subgroup matrix with different characteristics. What the scope is (workgroup), what it's roll is, what operations it can be on, then the size. Felt it looks really nice to have those broken out. Embedding things in names is kinda garbage. We thought the more generic versions are fine. These are not types most shader authors use when rolling out a graphics thing, these are used in teh depths of libraries everyone uses off the shelf. Writability doesn't make sense, I think, as a priority. Needs to be legible and regular.
* AB: Preference on the base name? group\_matrix vs collective\_matrix vs shared\_matrix. Not a big fan of cooperative\_matrix.
* JB: We didnt' have an opinion of group vs… don't like cooperative. Off the cuff, collective seems more vague. Though, corresponds to other things in spec like derivatives and other subgroup ops. That probably keys in with the rest of the spec well.
* SN: Bikeshed, the group\_matrix would use template names \< result which folks are likely to use in the code. Like var result. Would clash.
* DS: If it's context dependent name it would be fine
* AB: With enums we could scope them and use both name
* DN: I think template lists have to be a value, so has to be named.
* DS: Should be fixable?
* DN: May need large tweeks
* JB: We use template list params for var stuff. In cases like that it's easy to make it context sensitive. This is a type name which is the worst case. So, can't get away with that. That's too bad.
* DN: Can never remember if it's result or accumulate (or accum)
* JB: Left and Right are tough
* SN: Bigger issue for enumerants, would it be possible to make the name resolution context dependent. Resolve group\_matrix then know the types? It does intertwine name resolution with type inference
* AB: THink we'd just want to turn them into real enumerators that have to be scoped, MatrixKind::Left
* JB: Don't think folks will write this much by hand. That is a sour note though. Are there strong objects to collective\_matrix?
* DN: Yes, i hate that one. It's a nuance thing. Of the names presented, I like group\_matrix. Other strand was either keep everything as now, or go fully parameterized. Don't parameterize just left/right usage. group\_matrix is my favourite option. One other thing, what comes first, scope or usage
* DS: Scope
* JP: Yup
* JB: \<thumbs up\>. So `group_matrix` and templates everywhere
* AB: What about hte naming of the enumerate values
* JB: See how violent ti will be before requiring that, so defer that until we see what the editors say
* JP: What work?
* JB: We don't have Enum proposal yet, so we can't, do we want to block?
* AB: That's what I"m asking
* JB: I think we would have too, if we go with enumerants. If we have accepted that dependency, then we can start with requiring fully qualified template params and then if valuable to make that less verbose then we can consider adding some kind of context sensitive name lookup as almost a separate thing. Something that could be changed later. Does that sound right?
* AB: Grammar is just expression right now.
* JB: So if this proposal depends on enumerants, works fine as the expression names a member of the Enum.
* DN: Yea, those enums are values and we're done.
* JB: So, `group_matrix<MatrixScope::workgroup, MatrixKind::left, f32, 3, 2>`
* DS: That's ….. horrifying.
* JB: Am I off base that it’s more important to have precision than concision in writing?
* AB: Can also use aliases to make nicer.
* JB: **RESOLUTION, `group_matrix`, fully qualified template params, need to do enums faster.**
* SN: Seeing there are now 6 params, you'd usually bundle in a struct and pass in, but don't know if you go there?
* JB: We don't have anything like type level values
* AB: I think you're saying it would be a const-expression. And would like a const-expr struct as a template param. Add it to the issue and we can consider it.

## [\[subgroup matrix\] Allow subgroup\_matrix types in private address space? · \#5435](https://github.com/gpuweb/gpuweb/issues/5435)

* JB: A year ago we called this low-priority. Still low-priority? Move to M4?
* JB: Talked about uniformity changes required, wasn't sure if it was valuable enough to make it worth it. It's a year later, now?
* AB: Happy to push this, M4 is good
* JB: **RESOLVED: M4**

## [Proposal: framebuffer fetch · \#11089](https://github.com/gpuweb/gpuweb/issues/11089)

* MW: At F2F, presented tile shading which isn't applicable to a lot of hardware. A subset of that is framebuffer fetch, read the colour attachment that is bound to the render pass. Framebuffer fetch coherent allows reading from buffer being written too. Can do programmable blending, light passes. Perf optimization for a lot of mobile hardware. No new language features other then advertising framebuffer fetch is available so can read from render target. D3D needs ROD for framebuffer fetch coherent to read/write in the same pass. Small feature we could be able to add. Not sure about milestones.
* JB: Mozilla when looking, had to read very carefully to understand why this is implementable everywhere. At least with Vulkan, says needs extensions, but I think you're saying we have subpass input attachments everywhere and that's the universal fallback and that's how we'd do this?
* MW: THat's my understanding, yes. If it would help, can try to make a vulkan input attachment prototype.
* DN: I like the feature, we're scheduling constrained, so wouldn't push too aggressively for a few months. Dawn has some ([https\://dawn.googlesource.com/dawn/+/refs/heads/main/docs/dawn/features/framebuffer\_fetch.md](https://dawn.googlesource.com/dawn/+/refs/heads/main/docs/dawn/features/framebuffer_fetch.md)).
* AB: On one platform.
* JB: M3?
* MW: M3 sounds great.
* JB: **RESOLVE accept proposal.**
* JB: It's framed as a language extension, just doesn't seem appropriate since compat can't do it. Language extensions are really just things like compiler syntax. Things that have no engagement with platform support or features. This looks like something that is carefully designed to be widely implementable but seems like an enable extension. If others feel different, interested in hearing.
* AB: SubgroupId was based on enable but was a language feature that is usually done in hardware. Some precedence there if there universal. If not all of it can be done then some has to be an enable, and possibly multiple. Could get behind language feature if it (or part of it) can be done everywhere.
* MW: Coherent is spec'd as enable extension.
* JB: We've got a mix. My feeling was this should be enable but don't have a strong opinion
* MW: Would be fine from our side as well.

## [\[bindless\] Should we add a builtin to access the metadata about a resource? · \#11097](https://github.com/gpuweb/gpuweb/issues/11097)

* AB: Came out of previous meeting. THinking about shader print and how bindless is implemented, would be nice to give users some breadcrumbs/debugability into something very opaque. Should we have something like this? Some suggestions in the request. Maybe a mode in the API, that when things go wrong, the implementation gives more information. If this is something the implementation could add over time could expand as needed. Something you'd have to go and enable, not on when shipping. Could also get behind a special print call if we think thats easier "tell me about this resource" could be it's own builtin that you give an index. Does seem like folks are interested in the mode, so seems useful.
* JB: Is this something that Chrome has internally already.
* JP: Have a prototype that can do something to print out information about a binding if it's not there
* JB: So, the cool thing, not what's proposed here. There is interest in setting this aside for something more ambitious for debugging.
* AB: Happy to push this to the API side for a mode.
* JB: Lets do that. Maybe close this in favour of a new issue that sketches out the mode and a design
* JP: Does this need standardization? If it's a developer feature
* AB: Just the bit in the API to turn it on. How much info you get. When you request an adapter you get a DebugAdapter or something
* JB: And some information on how the info comes back? Just goes to the console?
* AB: Yea, don't know enough about the API side, but probably?
* JB: **RESOLUTION: Not going to do this, close issue, and create an API issue/proposal for Debugging adapters or devices to provide this diagnostic information.**

## [\[wgsl\] Make finite math assumption violations a dynamic error · \#11112⁠](https://github.com/gpuweb/gpuweb/pull/11112)

* AB: During testing, discovered that currently spec says no inf/nan and it's a shader creation/pipeline creation or will get an indeterminate value. From testing it's a dynamic error not value, compiler makes assumptions because it's UB in underlying platforms and compiler aggressively optimizes. So, we propose upgrading to dynamic error. Similar to out of bounds access, make safe but can't tell you much more. Tried hard to make it work, but coudn't on Vulkan/GL. Maybe in future have extension with inf/nan but need it this way for now. [Put up CTS tests](https://github.com/gpuweb/cts/pull/4743) to ensure safety around this where we've seen issues before.
* JB: So, with the other dynamic errors, they're, for indexing, can return any element or a placeholder value. What bounds does the spec put on what happens when an inf/nan appears unexpectedly.
* AB: None beyond we keep you safe.
* JB: Haven't reviewed spec language, need another week before we can resolve. In principle this seems like the right thing to do. Mozilla will take an action item to give an approval. Other then the language details, this seems uncontroversial. **RESOLVE to accept with the assumption of editorial discussion? So, offline approval when editorial happy**
* DN: Sounds good to me
* MW: \<thumbs up\>
* AB: Linked the CTS, please try it. Could go tighter, that might be useful to you.

# Discussions

## [Add subgroup barrier to subgroups proposal · \#4437](https://github.com/gpuweb/gpuweb/issues/4437)

* JB: In the last meeting, we passed over this quickly because we thought it could only be implemented on Vulkan, failing our “at least two” principle, but it seems like it can be implemented on Metal as well. We also previously added `subgroup_id`, which was another blocker.
* JB: Was proposed by Raph, subgroup barrier that only requires subgroup uniform control flow. But ensures that any writes from other lanes are visible within the subgroup. Had comments and an example, recently FelixK, after Paris, said he thought this would be very useful. Would allow proper subgroup specialization. (Not sure what that refers to). Two other concerns turned out addressed, have implementations for both Metal and Vulkan, not for D3D. Have polyfilled subgroupId. Seems that the way has been cleared
* AB: FYI, SM6 has SubgroupId now.
* JB: Wanted to see what committee things, implementable and valuable?
* AB: Seems to have value, but compared to internal priorities pretty low. Same time, for platforms that support not hard to implement. Late M3 at best. If folks ask more, could bump up.
* JB: Lets call M4, then if more folks request and say it's important we can reconsider. **RESOLVED: M4**.

## [Subgroup Matrix Element Access · \#11077](https://github.com/gpuweb/gpuweb/issues/11077)

* JB: Stretch goal. This is a big, detailed proposal, so if people haven’t looked at it before seeing it on the agenda we may not be ready to comment on it.
* JB: Suggested extension to subgroup-matrix proposal. Allows for participants in a subgroup to get access to their own elements of hte matrix. What's tricky is that it's implementation defined (or varies) how much of the subgroup matrix each invocation is carrying in it's state, could be one or several elements. So, one thing that worries me about this was if it increases fingerprinting by revealing that information. Also, wondered if folks had concerns about how widely implementable it is. Some investigation, but left with some vague questions
* AB: Can be implemented everywhere but in Vulkan requires an Extension. Wouldn't want to do as part of base extension, would put on top as a new enable. Don't think it will roll out, unless we take 2 years for group\_matrix, don't think it will be widespread enough and you'd lose a lot of devices. Would rather get the base abilities and have this as an enable.
* JB: Ok. That makes sense to me. Sounds like in your sense this is valuable and folks would get value from them
* AB: Would want discussion at what point is this appropriate and how much functionality goes into the enable. Don't want 50 group\_matrix enables. Whats group\_matrix 1.1 or what the versioning is (or buckets). As for fingerprinting, dont' think it's more. It's probably per architecture at least per family the way the data distributes is consistent for hardware.
* JB: Next one 11078 exposes shapes which is fingerprintable
* AB: We have that already with the exposed geometries
* JB: So, is the material in 11078, is the additional information, that doesn't add much entropy to what we already expose
* JP: Yes, the base subgroup matrix is already per IHV, all have separate set of configs. Maybe more fine-grained then per IHV
* AB: Could see this changing per architecture. Still a new hardware feature, so not sure how much that's happening. Would expect in 5 years, will have hardware that supports new geometries.
* JB: So, **Resolve, we want 11077 to be a separate extension from subgroup-matrix**. Can give the PR author that feedback. Committee does consider it valuable functionality.
* JB: Looks like it assumes each has one value to operate on?
* AB: That's not true, it depends
* JB: Does this proposal allow that?
* AB: Yes. Most tell you size per invocation. Can ask if a index is valid adn get the coordinate
* JB: That's the get capacity thing in Metal. I see. It gives a map of where your elements are within the matrix and then you have to figure out what you do with that
* AB: Lets you do your own custom operations
* JB: That makes sense, thanks.

## [\[Subgroup-Matrix\] Investigation : Workgroup Matrices and Flexible Dimensions · \#11078](https://github.com/gpuweb/gpuweb/issues/11078)

The committee didn't have time to discuss this agenda item in this meeting.

## [Compose Subgroup Matrix Operations \#11079 \- gpuweb](https://github.com/gpuweb/gpuweb/issues/11079)

The committee didn't have time to discuss this agenda item in this meeting.

# Proposals to review

Please review the following proposals over the course of the next few weeks, and file issues for suggested changes, unclear text, areas where investigation is needed, and so on. These issues can then be discussed in committee as necessary.

While committee members may always request changes at any point, the hope is that once the committee has resolved all the issues raised and a proposal ‘graduates’ from this section, it is reasonable for the proposal’s authors to begin drafting a PR against the spec itself.

* Subgroup Matrices ([subgroup-matrix.md](https://github.com/gpuweb/gpuweb/blob/main/proposals/subgroup-matrix.md))
* Bindless resources ([bindless.md](https://github.com/gpuweb/gpuweb/blob/main/proposals/bindless.md))
* WGSL Bindless Filterability Validation ([bindless-filterability-validation.md](https://github.com/gpuweb/gpuweb/blob/main/proposals/bindless-filterability-validation.md))
