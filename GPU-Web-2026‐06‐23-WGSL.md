# WGSL Agenda and Minutes \- June 23, 2026

**Chair:** JB  
**Scribes:** JB, DN
# Attendance

WIP, the list of all the people invited to the meeting. **In bold, the people that have been seen in the meeting:**

* Apple  
  * **Mike Wyrzykowski**  
* Google  
  * **Alan Baker**  
  * **David Neto**  
  * **James Price**  
  * **Natalie Chouinard**  
  * **Ryan Harrison**  
* Microsoft  
  * **Rafael Cintron**  
* Mozilla  
  * **Jim Blandy**  

# Announcements/Meta

### Administrivia

* WebGPU Face-to-face meeting in Paris  
  * Nov 3-4 (Tue, Wed), with public WebGPU event on Nov 5 (Thu)

### FYIs and notable offline merges

* Compat: add validation for storage texture binding ([\#6305](https://github.com/gpuweb/gpuweb/pull/6305))  
* Create filterability validation proposal. ([\#5614](https://github.com/gpuweb/gpuweb/pull/5614))

# Timebox (until XX:20)

* Buffer view spec [PR. \#6291](https://github.com/gpuweb/gpuweb/pull/6291) text reviewed and approved by editors.  
  * Please review.  
  * WIP: CTS review. [PR \#4652](https://github.com/gpuweb/cts/pull/4652)  
  * WIP: Sample: variant for wireframe.  [https://github.com/webgpu/webgpu-samples/pull/568](https://github.com/webgpu/webgpu-samples/pull/568)  
  * DN: This is now ready for committee review, please take a look

# Discussions

## Add extension subgroup-size-control [\#5578](https://github.com/gpuweb/gpuweb/pull/5578)

* JB: PR and CTS have been revised. CTS results from Chrome CI should be available by meeting time. Let’s look at those and decide the next step (to merge, hopefully).  
* JP: CTS runs have passed on Chrome CI, modulo an unrelated bug in Chrome.  Consider the CTS good.  
* DN: Google says take the PR.  
* JB: Mozilla say take the PR.  
* **Resolved: Take the PR.**

## Clarification of Sample Mask with respect to Sample Shading \#[5457](https://github.com/gpuweb/gpuweb/issues/5457#issuecomment-4381648696)

* PR [6266](https://github.com/gpuweb/gpuweb/pull/6266) rewritten to match the new consensus   
* Landed CTS to allow new behaviour.  
* DN: After the previous meeting, we resolved to allow either behavior regardless of whether sample-rate shading is occurring. The PR is updated, the CTS has been updated to allow either behavior (a relaxation), everything seems to be passing.  
* JB: I haven’t had the chance to review \#6266 yet, but barring any surprises I think this is ready to land. I will mark as approved on GitHub, and then we can land.  
* **RESOLVED: take the PR pending JimB’s review**

## Fragment\_depth PR [\#6299](https://github.com/gpuweb/gpuweb/pull/6299)	

* Looking for committee approval for the PR and signoff that we can land PR and CTS when CTS is written  
* DN: Dan has written the spec change, which has been reviewed by the spec editors and approved by Mike W.  
* JB: Still needs Mozilla review. I’ll get to this shortly.  
* DN: Mike asked about the benefit across backends. This allows for early culling of fragments, and therefore theoretically improves performance.  
* MW: Metal isn’t taking advantage of this potential optimization yet, but perhaps adding it to the spec will encourage them to do so.   
* DN: Would you like a note suggesting the optimization?  
* MW: That’d be nice, but not strictly required.  
* JB: I don’t think we can mark this “resolved pending review”, because it’s a larger PR. Hopefully we can close this next meeting.

# 💍 Proposals to review

Please review the following proposals over the course of the next few weeks, and file issues for suggested changes, unclear text, areas where investigation is needed, and so on. These issues can then be discussed in committee as necessary.

While committee members may always request changes at any point, the hope is that once the committee has resolved all the issues raised and a proposal ‘graduates’ from this section, it is reasonable for the proposal’s authors to begin drafting a PR against the spec itself.

\[buffer-view\] Viewing the content of a storage buffer as different types. [\#5338](https://github.com/gpuweb/gpuweb/issues/5338)

* [`buffer-view.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/buffer-view.md)

Subgroup Size Control [\#5545](https://github.com/gpuweb/gpuweb/issues/5545)

* [`subgroup-size-control.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/subgroup-size-control.md)

WGSL Proposal for fragment depth (less, greater, any) [\#5342](https://github.com/gpuweb/gpuweb/issues/5342)

* [`fragment-depth.md`](https://github.com/gpuweb/gpuweb/blob/main/proposals/fragment-depth.md)
