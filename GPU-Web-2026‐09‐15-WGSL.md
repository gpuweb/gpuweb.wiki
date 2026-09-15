# WGSL Agenda and Minutes \- Sep 15, 2026
**Chair:** JB
**Scribes:** DS
# Attendance
WIP, the list of all the people invited to the meeting. **In bold, the people that have been seen in the meeting:**
* Apple
  * Mike Wyrzykowski
  * Ruthvik Konda
* Google
  * Alan Baker
  * dan sinclair
  * James Price
  * Ryan Harrison
  * Steven Perron
* Mozilla
  * Jim Blandy
* WESL
  * Lee Mighdoll
  * Stefan Brandmair (Stefnotch)
* **Mehmet Oguz Derin**
# Announcements/Meta
### Administrivia
* Welcome to Ruthvik Konda, from Apple
* Please start adding topics to [Agenda / Minutes for GPU Web WG Paris F2F meeting 2026-11-03/04](https://docs.google.com/document/d/1d1Lkyhg4ucAxHOhFjt3xvdrxECU9j1ZPdhJenR3IFpc)
### FYIs and notable offline merges
* wgsl: support swizzle assignment ([\#5268](https://github.com/gpuweb/gpuweb/pull/5268))
* Add \`texture-compression-unaligned\` feature to relax texture size block alignment requirement. ([\#6312](https://github.com/gpuweb/gpuweb/pull/6312))
# Timebox (until XX:30)
## \[wgsl\] Add proposal for WGSL namespaces. [\#7310](https://github.com/gpuweb/gpuweb/pull/7310)
* JB: The WESL team will also be preparing a proposal based on WESL modules.
* **RESOLVED: accept as proposal.**
## Add limited support for 64 bit atomics [\#5071](https://github.com/gpuweb/gpuweb/issues/5071)
* JB: Since \#5610 is approved and the CTS changes have landed, can we close this?
* JB: Has 4 reviews from Mozilla, Google and Apple, so lets merge.
* **RESOLVED: Merge the PR**
## \[bindless\] Add aliasing updates for bindless to WGSL spec [\#5581](https://github.com/gpuweb/gpuweb/issues/5581)
* JB: My understanding is that once [\#5611](https://github.com/gpuweb/gpuweb/issues/5611) has landed in the WGSL spec, the bindless proposal can just say that \#5611’s language extension is required.
* JB: Just need to update bindless proposal to say to update the new extension? Is there more required?
* AB: Don't think we need it strictly requiring, but i think it's useful. It's limited usecase. Up to us if we want to require. Should just tie up to the other feature.
* JB: So, technically, could still have it turned off and have limited use of bindless
* AB: Yes. Can't pass around to functions I think would work around rules. We don't have a single table variable, we just have accessor builtins.
* JB: For the WGSL spec, seems like closing would not require adding to the bindless proposal that changes WGSL since unrestricted aliasing is it's own thing
* AB: I think so
* JP: Do we need to do anything for textures? If you don't have the other extension could pass 2 textures to a function, we have nothing in the analysis that say they can alias
* AB: Not clear if that's aliasing
* JP: Agree not clear, should figure it out. Especially if we want bindless without the other extension.
* AB: Guess so. I think it doesn't turn out to be aliasing based on implementation but would have to check the implementation.
* JB: When we get ot bindless filterability there is interesting stuff going on that I think will come back and effect how we decide this one.
* DS: I think we can just update the bindless proposal to require the alias extension, and close this. If we loosen bindless we'll need to re-investigate this issue, but can re-open in the future.
* JB: Expecting the bindless authors will just take into consideration the committee thoughts, and don't think we need to close it.
# ️Discussions
## WGSL Bindless Filterability Validation [\#6364](https://github.com/gpuweb/gpuweb/issues/6364)
* [bindless-filterability-validation.md](https://github.com/gpuweb/gpuweb/blob/main/proposals/bindless-filterability-validation.md)
* DS: original proposal had annotations. Realized those were hard to work with, but guessing game coming from SPIR-V. Validation code was also tricky. Functions didn’t need it since we already supported sampler parameters. New proposal doesn’t require them.  Call sites do the checking for the right types. Adds predication in the shader. Can substitute loads with bad samplers with a zero.
* JB: usability issue sounds like. Instead let authors off the hook and implementations do the work.
* DS: could add annotations in the future.
* LM: analyzer folks will ask could we do the checking?
* DS: not impossible, but there wasn’t an easy set of rules. Filterability requirements depend on use. Also from SPIR-V you have to guess in some cases
* JB: general principle that more inference is happening more effort in diagnostics is needed
* DS: better to “just work” and then add feature to improve performance later
* JB: impl idea: would it be possible to check format at texture fetch time? Pass two texture handles around and know which to use.
* AB: couldn’t do a select, need real predication in some languages.
* JB: do we require uniform indices?
* AB: decided no. allow non-uniform
* JB: meta-question: how do we as the committee want to interact with proposals
* DS: case-by-case basis. Usually on author to re-raise it at committee
* DS: hope to update before the F2F
## Triage questions:
### Support "uniform texel buffer" and "storage texel buffer"? [\#162](https://github.com/gpuweb/gpuweb/issues/162)
* JB: I think GitHub automation incorrectly moved this to “In Progress”, but I don’t remember us prioritizing texel buffers, and the texel buffer proposal didn’t make the top three list, so I moved this to late M2.
* Yes, late M2 is okay for this
* JB: \[added after meeting\] In triage discussion, we decided that since we were unlikely to work on this, let alone land it, before November, it didn’t belong in M2.
### Let developers statically assert uniformity of control flow and expressions. [\#6955](https://github.com/gpuweb/gpuweb/issues/6955)
* JB: New issue. Added at bottom of M2 stack. Raise?
* JB: \[added after meeting\] In triage discussion, this was connected to bindless, so moved to the top of M2.