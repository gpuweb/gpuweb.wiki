# Combined WGSL+API Agenda and Minutes \- April 8/9 2026

**🪑 Chair:** JB  
**⌨️🙏 Scribes:** JP, DN, KN  
**⌚ Time:**

* **Wednesday, April 8 6-7pm** Americas/Los Angeles, **9-10pm** Toronto  
* **Thursday, April 9: 9-10am** Beijing, **3-4am** Paris

# Attendance

The people that have been seen in the meeting:

* Apple  
  * Mike Wyrzykowski  
* Google  
  * Alan Baker  
  * David Neto  
  * Gregg Tavares  
  * James Price  
  * Kai Ninomiya  
* Intel  
  * Hao Li  
  * Jiawei Shao  
  * Jie Chen  
* Microsoft  
  * Shaobo Yan  
  * Zhaoming Jiang  
* Mozilla  
  * Jim Blandy  
* Mehmet Oguz Derin

# Discussions

## Dealing with native spec failing GPUs [\#5607](https://github.com/gpuweb/gpuweb/issues/5607)

* GT: We run into a lot of issues where end up doing nothing about them.  Should we remove those tests and ignore them, or keep them. The sentiment I got from folks who want to ignore the failures is “it’s just a visual glitch”. But then I explored and could document cases where it “would ruin your app”.  What should we do? I wanted a consensus written down.  If we end up saying the tests can return anything, then we should remove the tests.  
* AB: Do we have a list of devices that fail these tests individually?  I understand there’s a lot of failures.  Is each test a narrow slice of devices, or how broad is it?  
* GT: I only have what we test.  And we don’t test everything certainly.  From our CQ, Intel HD Graphics 630 (?) have lots of cube map problems.  All M\* Macs we have fail with texture bias. … Pixel 6 has trouble with offsets; pixel 4 has trouble with Grad. AMDRadion Pro W(?) has problems with texture-gather.   
* JB: Mozilla’s test infra does not have good broad coverage of devices, so I want to speak with some humility here. I think WebGPU is definitely trying to be the portable solution. Being broadly portable is critical to the value we bring to the web here.  I assume if there’s any way to achieve portable behaviour, if it can be done portably and efficiently on most modern devices. And if we have to polyfill on the old devices, then so be it. If there’s something we can’t get right on the significant section of the audience, then we have to remove the promise. If there’s something where there’s just a few devices that we can’t get right, then it makes sense for us to document errata to a specific device or driver. We’re the only people who are going to have that kind of data.  This issue is too broad to act on. We want to take these tests one by one, look at them individually, and ask: How widespread is the failure. If it’s just a few devices then call it errata. If it’s broad set of devices we can’t reasonably denylist or fix, then we should withdraw the promise.  
* AB: Speaking of errata (link [https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/mustpass/main/waivers.xml](https://github.com/KhronosGroup/VK-GL-CTS/blob/main/external/vulkancts/mustpass/main/waivers.xml)).  That’s an Vulkan CTS waiver list. To give an idea of what hardware bugs exist, for Vulkan.  Look; there’s a lot of problems.  HW vendors plead “i have to support vulkan but our hardware can’t do XYZ”.  
* GT: We could put crowd-source gathering results.   I’ve never used offsets,  but they seem to be a problem.  Maybe it’s rare, maybe it isn’t?  
* JB: The CTS can’t tell you what is broadly used. It’s unfocused.  The only way to know is to collect bugs from people saying “your browser is broken”.  
* KN: I’m interested in letting people contribute CTS results.  Not sure if it’s worth the work, but it’s an interesting idea. I think there are people that would really like to do it.  
* JB: For myself, I would break it up into separate issues for each (cluster of) issue.  I think this is overbroad, and instead focus on specific failures.  We don’t have to do the research ourselves. We can curate the data.  
* DN: One of our hopes is that GPU vendors would take our test suite and use it to qualify their own code quality. But we may have CTS bugs etc, so I’ve always been a bit hesitant about that because I want to make sure that people who do this get a good signal out of that. Not sure where we are, but think the information we get out of this is really informative. Either we learn something (fix spec etc), or the vendor learns something. I would be really sad to delete or mutate tests, would rather have errata. What we’ve put into the spec is supposed to be how we understand how these features are working. When we have a discrepancy we are likely missing coverage in someone's suite at the platform level. So I think it’s worthwhile to chase these things down. I would be hesitant to remove promises.

## wgsl: support swizzle assignment PR [\#5268](https://github.com/gpuweb/gpuweb/pull/5268) issue [\#737](https://github.com/gpuweb/gpuweb/issues/737)

* DN: PR is no longer Draft.  
  * Tint has implemented this, and written CTS tests.  
  * **except** for the updates to uniformity analysis.  That’s coming soon.  
  * David is the spec point of contact; Natalie for implementation and CTS  
  * **Call to action: review the PR?**  
* DN: (explaining changes in the PR, details in PR)  
* JB: Do you have any experience yet with how well the behavior that WGSL requires matches the behavior you get in the downstream languages?  
* DN: Not really, we do not trust the downstream compilers so we fully lower it in our compiler.  
* JB: Mike has approved the PR. So waiting for approval from Mozilla. Then needs re-review when uniformity changes are in. And CTS.  
* DN: CTS is all in except for the uniformity coverage.  
* JB: Content from Toronto F2F looked thorough, don’t anticipate any showstoppers.

## Add extension subgroup-size-control PR [\#5578](https://github.com/gpuweb/gpuweb/pull/5578) issue [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* JB: CTS implementation status?  
* Child issues first.  
* JB: PR needs to be revised with our decision on \#6241, but otherwise seems very straightforward.  
* KN: Third limit \- maxComputeWorkgroupSubgroups. Is that also something that we don’t need?  
* JS: This matches the validation for Vulkan. Total invocations in the workgroup when we use the subgroup size. On Intel the maxComputeInvocations is 1024, but this maxComputeWorkgroupSubgroupCount is 56, so we need the extra limit to validate.  
* JB: But given the approach we decided to take in \#6241 we can just treat this as an uncategorized error, is that right?  
* JS: Only needed on Vulkan. No such limitation on D3D12.  
* KN: Does James have input on this one?  
* JP: Sorry, haven’t thought about this one yet.  
* JB: Have clear next steps for this issue. Let’s keep making progress on the issues/PR.

### \[subgroup-size-control\] Implementation on Metal [\#6240](https://github.com/gpuweb/gpuweb/issues/6240)

* JS: Question is whether the feature should be exposed on Metal or not. Metal documents that it is you cannot assume any SIMD width. But we see many open source projects that assume SIMD width is 32 for Apple Silicon GPUs (including Dawn). So we can expose the extension on Metal+Apple, just not for older GPUs.  
* JB: When one can tell from the Adapter what the subgroup size will always be, it is easy enough for the browser to offer the feature with the one subgroup size. On other adapters we just don’t offer subgroup-size-control. DN offered general agreement. Interested in Mike’s feedback.  
* MW: I think that this cannot really be supported on Metal. As long as this is optional then it is fine. Metal allows you to see the size but not control it.  
* JB: Does the subgroup size ever vary on Apple Silicon?  
* MW: I believe it’s not guaranteed. It’s generally 32 but it may sometimes be 16 I think.  
* JB: So newer generations of hardware could use a different subgroup size?  
* MW: Technically possible, yes.  
* JB: So if browsers do hardcode subgroup size to 32, they do so at their own risk.  
* MW: Yes.  
* JB: Seems like people will probably decide what the risk is. If they are willing to take the risk they will advertise it as a constant, otherwise they will just not expose the feature. Either way they have a way forward on this.  
* (thumbs up from JS and MW)  
* **Resolved as described above.**

### \[subgroup-size-control\] New attributes explicitComputeSubgroupMinSize and explicitComputeSubgroupMaxSize in AdapterInfo [\#6241](https://github.com/gpuweb/gpuweb/issues/6241)

* JS: D3D12 uses the WaveLaneCountMin/Max attributes to limit the sizes that you can specify. Added new attributes because sometimes these attributes do not exactly capture the range of valid sizes.  
* JB: I didn't quite understand the comment here about uncategorized error, "The argument is that…". If apps have specialized code for a subgroup size that's available, they'll use that, if not, they'll use an algorithm that doesn't require control. So they need to know what range of sizes they can choose. Are you saying they need to catch uncategorized errors anyway due to it being likely they'll hit them?  
* JP: I view that as being two different classes of users of this feature, at least as far as we have seen in native code. Main way I expect people to use this are expert users trying to eke out last 5-10% of performance. These developers typically coding to a particular architecture, e.g. Intel Gen12, therefore I should tile my data like this to get the best utilization of the memory hierarchy etc. Don't expect many of these users will look at min subgroup size being 8, and just choose based on that. Coding based on the whole architecture. Many of these users will not look at these, just say, if Intel, use 16/32, if NVIDIA, use…. Maybe some developers will try to be more generic, maybe some autotuning algorithms. Those will have to be resilient to uncategorized errors, especially register pressure. We have subgroup tests right now that hit these. Given the first class is the most common, think we should design for it, and uncategorized still exists as hatch for the latter.  
* JB: So apps have very specialized, very device-specific code for different architectures.  
* JP: And if you don't have that specialization already, you are not likely to be interested in knowing the subgroup size range.  
* DN: There should be at least one subgroup size that does work. The CTS test can allow \[uncategorized errors\] on some subgroup sizes, but should test that at least one succeeds.  
* JP: For at least some of these corner cases, like the Intel case where subgroupMinSize=8 but the min requestable is 16, I think that is a bug in the driver that is fixed in newer generations of the hardware. So people should hit that corner case less frequently.  
* JS: It only happens on Intel Gen12.  
* JB: Specific to a driver or to the hardware?  
* JS: It happens on Gen12. Not a bug.  
* JB: If upgrading a driver would make having two sets of limits unnecessary, then we shouldn't have two sets. If there is one generation of hardware that requires this API surface, then I think we have to ask how prevalent that hardware is. If older, then say that hardware doesn't support that feature. API surface should be something that we expect to serve a significant slice of devices going forward, not just for a small subset of devices that we expect to age out. (Don't know how old or prevalent Gen12 is.)  
* JS: … There is also the max size. In dawn right now expose as high as 128 but never true \[for compute\]. Also D3D12 doesn't treat these two things as conceptually equal.  
* JP: Haven't gotten input from Microsoft about whether that D3D12 limit is usable. May be the case that on newer devices it is.  
* JS: On Intel it is reliable.  
* JS: Without these limits exposed, CTS needs to try all possible sizes and see what works.  
* JB: As DN says, it does make sense to have spec language that guarantees *some* size will work.  
* JB: **Resolution, don't offer those two attributes on GPUAdapterInfo?**  
  * JP, DN, MW: \+1

### Add extension subgroup-size-control PR [\#5578](https://github.com/gpuweb/gpuweb/pull/5578) issue [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* JB: Update on the CTS coverage for this?  
* JS: Have not continued work on it because of the open spec questions.  
* JB: The text generally looked good except for the changes we just discussed.  The PR as it stands now assumes the attributes will be added. It needs to be revised for that.

* KN: Question about that third limit:  `maxComputeWorkgroupSubgroups`.  Do we need it still?  
* JS: Matches validation on vulkan. Limits total invocations depending on subgroup size. For example on Intel, the max invocations is 1024, max subgroup count is 56\.  
* JB: Given approach in \#6241, sounds like we can treat this as an uncategorized error as well?  
* JS: Only exists on Vulkan. D3D12 won't report any error.  
* JP: I haven't thought about this limit yet. Not sure.

# 💍 Proposals to review

Please review the following proposals over the course of the next few weeks, and file issues for suggested changes, unclear text, areas where investigation is needed, and so on. These issues can then be discussed in committee as necessary.

While committee members may always request changes at any point, the hope is that once the committee has resolved all the issues raised and a proposal ‘graduates’ from this section, it is reasonable for the proposal’s authors to begin drafting a PR against the spec itself.

\[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* [`buffer-view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/buffer-view.md)  
* [`reinterpret_view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/reinterpret_view.md) (alternative proposal, but let’s keep discussion of both in \#5338)

Subgroup Size Control [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* [`subgroup-size-control.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/subgroup-size-control.md)

WGSL Proposal for fragment depth (less, greater, any) [\#5342](https://github.com/gpuweb/gpuweb/issues/5342)

* [`fragment-depth.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/fragment-depth.md)