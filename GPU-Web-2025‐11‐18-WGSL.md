[Google Doc for these minutes](https://docs.google.com/document/d/1kTmVO9okQZOotWtCNDzRaF-rPXgyIVJ-u5PEe7rnjQc/edit?tab=t.0)

# Attendance

* Apple  
  * **Mike Wyrzykowski**  
* Google  
  * **dan sinclair**  
  * **David Neto**  
  * **James Price**  
  * **Peter McNeeley**  
  * **Ryan Harrison**  
* Mozilla  
  * **Jim Blandy**  
* WESL  
  * **Lee Mighdoll**  
  * **Stefan Brandmair (Stefnotch)**

### FYIs and notable offline merges

* Stefnotch says: “Hello, [wgsl-analyzer](https://github.com/wgsl-analyzer/wgsl-analyzer) is pretty usable now. Please tell us about all issues you find, and help us prioritize features.”  
  * LM: We could do a demo of the analyzer in a future meeting if desired  
  * LM: Been working on param const, as discussed at the F2F, still in progress, might be good to talk about  
  * LM: New test library for node, based on Dawn’s node implementation, gives unit tests for compute and fragment shaders, and visual regression tests.  
* Language feature for relaxing uniform address space layout ([\#5347](https://github.com/gpuweb/gpuweb/pull/5347))  
  * With conformance tests  
  * Will ship in Chrome 144  
* Add subgroup\_id language extension ([\#5416](https://github.com/gpuweb/gpuweb/pull/5416))  
  * With conformance tests  
  * Will ship in Chrome 144

## \[subgroup matrix\] Should types be parameterized with override-expressions? [\#5434](https://github.com/gpuweb/gpuweb/issues/5434)

* DN: Have matrix types with sizes that you want parameterizable. We have for const-expression, should we allow override expressions. Adds additional delay in resolving which makes more flexible. Internally haven't seen code that would take advantage as those sizes are wrapped in loop parameterization. Mob of code doing loops and declarations which have to be queried from device params. So don't think there are strong use cases for additional flexibility and parameters flow into other parts of code. So would like to leave as const-expression  
* JB: Thought sizes also constrained by platform?  
* DN: Yes  
* JB: So can't just be arbitrary but could have a choice of a few sizes  
* DN: Feature is complicated, so expect this to be generated code (or from generated tool in browser). When presented as a WGSL shader will already be elaborated. Don't think extra flexibility warrants complexity  
* JB: Only const is forward compatible. So, it's the risk averse choice. Mozilla thinks this is fine.  
* MW: \<thumbs up\>  
* JB: Answer to headline is No. (agreement with MW)  
* **JB: RESOLVED: const only**

## \[subgroup matrix\] Allow subgroup\_matrix types in private address space? [\#5435](https://github.com/gpuweb/gpuweb/issues/5435)

* DN: can declare a subgroup matrix in a function or module scope private. In buliltin function requires subgroup uniform value and control flow. Uniformity analysis says any mutable at module scope is non-uniform. Could be updated from anywhere with any value. Can't see far enough to deduce value. Poses problem by putting a value in there analysis breaks down. Would then require the shader author to disable the analysis through the diagnostic. Simple thing is to say don't allow that case to come up. What we were thinking internally is the issue of mutable module scope variables can be handled if you generalize uniformity by pretending they're initialized in uniform control flow at the entry point and passed in by parameters. We handle uniformity of parameter pass/return. A more general purpose way to solve entire problem. So, want to fork that as a separate uniformity enhancement and not worry about now.  
* JP: Alan suggested disallow for now.  
* JB: Is subgroup matrix predicated on making a distinction between subgroup and workgroup uniformity? Or hoping to get in without distinction  
* JP: no. Not coupled like that\> will probably do subgroup uniformity first as it's almost done, but can do subgroup matrix without it, just changes algorithms you can write. No hard spec link.  
* JB: Understanding is a subgroup matrix values representation is spread across all invocations so it's intrinsically subgroup uniform. But, to be useful have to be workgroup non-uniform. So, WGSL declares these as non-uniform because it can't make the distinction.  
* DN: That's right.  
* JB: So having analysis say all values are non-uniform isn't going to be a problem?  
* DN: That is the problem we're coming up against  
* JB: Nothing to do with private at all, forgetting private, hopefully the analysis will say they're non \-unform.  
* JP: Without extensions can only use subgroup matrix with a single subgroup our you'll trigger errors. So, get some perf but not peak  
* JB: So workgroup is size of one subgroup?  
* JP: Yes, also diagnostic to disable subgroup-uniformity checks in the absence of subgroup uniformity.  
* JB: Wasn't aware, you can disable the uniformity check just for matrix but not barrier?  
* JP: Yes, we have the same for subgroup with a subgroup uniformity diagnostic control. In practise we as an implementor will ship subgroup matrix with subgroup uniformity as it isn't super useful  
* JB: One idea, if the proposal authors would prefer putting off private variables that seems fine, this is something we can add later. Does seem like we could just say a private variable that contains a subgroup matrix is assumed to be …. want to say assumed to be subgroup uniform. In the current spec would assume to be uniform. The idea being you'd use the type to say because the private contains a subgroup matrix the assumption that it's non-uniform is non-useful so assume it's uniform and require all assigned values to be uniform. Gets without a lot of work  
* DN: Interesting. Reflecting back, the logic behind is that you could have only correctly formed the original matrix before you stored it in uniform or subgroup-uniform control flow so therefore the source of the data must have been uniform. That seems to be sound.  
* JB: If you have a struct with an int next it breaks down  
* DN: Some notion that only a subgroup matrix in the variable.  
* JB: Yea, like an array   
* DN: No tainting by other things. Interesting. Given we have new information, lets let this stew and we'll think about it.  
* JB: Sounds good, we'll come back to this. (If the proposers prefer to set aside and call M3 that's also fine.)  
* JP: I'll say it's not clear to us there are lots of compelling use cases for module scoped vars. Usually in a function and scoped to the function. So not particularly motivated to solve this if we see other means to solve it.  
* JB: Devs can always desugar themselves instead of using a var and pass a pointer. The urgency is low.


## Out of bounds texture access with textureLoad with swizzle [\#5437](https://github.com/gpuweb/gpuweb/issues/5437)

* DN: At heart, we have robustness guarantees on texture loads. But there is a post-hock swizzle on the value. Guarantees on what comes out, when do you swizzle. Kai suggestion given the variability we'll see, as swizzle might be in shader, to add a 3rd option to what you can get from the result. So, adding a `with swizzle applied` case. You get `0, 0, 0, 1 with swizzle or without swizzle` and then some texel within bounds so UA can do own clamping. Personally fine with me.  
* JB: is another source of finger printing. Same as looking at primitive fringes. Those will vary a lot between implementations. So, has Greg observed both outcomes, the swizzle and non-swizzle outcomes in practice?  
* DN: Don't know. Comment from 5 days ago has some hex numbers, "which suggest swizzle is applied after out of bounds on Linux Vulkan AMD" (one vendor).  
* JB: No too surprising since it's found by CTS. Clearly passing on some and found one where it doesn't pass. Think adding the 3rd option is probably the best bet. Added thumbs up to last comment.  
* DN: Think we're fine to add 3rd option.  
* **DN: RESOLVED. Spec work to do.**  

## Allow storing handle types in lets, maybe returning them from some functions. [\#5339](https://github.com/gpuweb/gpuweb/issues/5339)

* Spec PR: [\#5389](https://github.com/gpuweb/gpuweb/pull/5389)  
* CTS PR: [\#4490](https://github.com/gpuweb/cts/pull/4490)  
* JB: Think we discussed but reached conclusion. Can't return but can put in lets.   
* MW: Thumbs up  
* JP: Do we need to see the cts tests passing on implementation before merge?  
* DN: Think it's prudent  
* JB: For complicated yes, and in general yes.  
* JB: Have spec pr and consensus to merge, waiting for CTS?  
* JP: CTS is also done, but we havn't implemented to verify CTS  
* JB: Would be nice to see CTS pass. So, in spirt waiting for CTS.  
* DS: So, once an implementation runs the CTS tests and passes both of these can land.  
* LM: Returning handle types from functions, is that future work or decided not appropriate?  
* JB: Future work. Found it persuasive from F2F presentation that it's valuable. It improves the abstraction of function. Seems important for programmers. Would be valuable. But woudl be pretty involved it sounded like. Haven't rejected feature just not yet.  
* DN: I'll file an issue to fork function returns off so it stays in the queue.   

## Future work

* JB: Of remaining proposals what would folks like to see first in upcoming agendas. Looks like immediate data is waiting for CTS. Bindless is a big proposal, discussing with Corentin will be months. So can take at a measured pace.  A sense of the priorities would be helpful.  
* DN: Have an ordered list.  
  1. Subgroup uniformity (think it's easy/low touch)  
  2. SubgroupMatrix  
  3. Fragment depth is in flight  
  4. Explicit binding layout parameters (interesting but we have homework)  
  5. Immediate data (in flight)  
  6. Texture sampler let (discussed above)  
  7. Buffer view (interesting but quasi bindless companion)  
  8. atomic min/max for u64 (some investigation to do on our side)  
  9. Texel Buffers (we're schedule bound, maybe January)  
  10. Swizzle assignment  
* JB: Helpful, will take back to talk to Mozilla folks. Will review. MW, thoughts, or can you take back to team?  
* MW: Will prioritize them with the team.  
* JB: The milestones are good block priorities but need a stack ranking.  
* LM: Issue for naga extension syntax? Naga has extensions we might want to enable.  
* DS: Should be able to do that now as `naga_`