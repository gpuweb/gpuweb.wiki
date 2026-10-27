# WGSL Agenda and Minutes \- Oct 27, 2026

**Chair:** JB
**Scribes:**
**Time:** **7-8pm** Paris, **2-3pm** Toronto, **11am-noon** Americas/Los Angeles \- NOTE CHANGED EUROPE TIME

# Attendance

* Apple
  * Ruthvik Konda
* Google
  * Alan Baker
  * dan sinclair
  * David Neto
  * Natalie Chouinard
  * Ryan Harrison
  * Steven Perron
* Microsoft
  * Rafael Cintron
* Mozilla
  * Jim Blandy
* WESL
  * Lee Mighdoll
* Mehmet Oguz Derin

# Announcements/Meta

### FYIs and notable offline merges

* Update validity conditions of device & buffer on mapAsync ([\#10971](https://github.com/gpuweb/gpuweb/pull/10971))
* Merged [PR 11058](https://github.com/gpuweb/gpuweb/pull/11058)  specify the results of dp{dx,dy}Fine, closing [\#4325](https://github.com/gpuweb/gpuweb/issues/4325)
* Update filterability document ([\#11049](https://github.com/gpuweb/gpuweb/pull/11049))
* Set adapter.state to "consumed" ([\#10470](https://github.com/gpuweb/gpuweb/pull/10470))
* Chrome unshipped frag\_depth due to HLSL backend issues
  * DS: Chrome briefly shipped fragdepth, but users pointed out an issue with HLSL: some configurations we allowed are not in Direct3D. \[Details escaped your typist.\] Unshipped in Chrome \- please do not ship this in your implementations until we have a change to investigate the actual restrictions we need to impose for this to be a portable feature.

# Timebox (until XX:30)

## \[wgsl\] Add a ray query proposal \- issue [\#11055](https://github.com/gpuweb/gpuweb/issues/11055), pull request [\#11056](https://github.com/gpuweb/gpuweb/pull/11056)

* JB: This was already briefly discussed in the API meeting, as a companion to [\#11054](https://github.com/gpuweb/gpuweb/pull/11054/), which proposes the `acceleration_structure` type for WGSL, and the API for creating them. This PR covers the WGSL extensions, so I wanted to bring it up with this meeting’s audience.
* ds: RayQuery will need a lot of committee discussion, this proposal is just to get things kicked off. There are a lot of undefined behaviors in the underlying platform features, and we’ll need to look carefully at the requirements and identify the portable subset. This proposal has lots of open questions, and will need extensive revision, but the proposal is a way to get the conversation started. Comments on GitHub are probably helpful.
* ds: This depends on the enum proposal, and is written as if enums exist.
* JB: Level of scrutiny for initial proposals is pretty low, to make way for discussion post-merge. Suggest we accept the proposal.
* *Resolved: document accepted to land as a proposal*

# Discussions

## Polish the [F2F agenda](https://docs.google.com/document/d/1d1Lkyhg4ucAxHOhFjt3xvdrxECU9j1ZPdhJenR3IFpc)

* JB: The list is sorted by category, not by schedule.
* JB: Additional topics?
* JB: Thoughts about what belongs on Day 1?
  * JB: WESL modules\!
  * DS: Corentin suggested day1 include topics likely to be discussed at dinner.

## Initial triage of [Milestone 3](https://github.com/gpuweb/gpuweb/milestone/5), our 2027 roadmap

* JB: As chair, I would like to know what order the committee would like to consider the Milestone 3 issues, and get that prioritization set down in [the project](https://github.com/orgs/gpuweb/projects/7/views/1). We’ll also be talking about this at the face-to-face.
