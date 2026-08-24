# WGSL Agenda and Minutes \- Aug 11, 2026

**Chair:** JB  
# Attendance

* Apple  
  * Mike Wyrzykowski
* Google  
  * Alan Baker
  * David Neto
  * James Price
  * Ryan Harrison
* Microsoft  
  * Rafael Cintron
* Mozilla  
  * Jim Blandy
* WESL  
  * Lee Mighdoll
* Mehmet Oguz Deri

# Announcements/Meta

### Administrivia

* Please start adding topics to [Agenda / Minutes for GPU Web WG Paris F2F meeting 2026-11-03/04](https://docs.google.com/document/d/1d1Lkyhg4ucAxHOhFjt3xvdrxECU9j1ZPdhJenR3IFpc)

### FYIs and notable offline merges

* Add buffer\_view language feature ([\#6291](https://github.com/gpuweb/gpuweb/pull/6291))  
* \[wgsl\] Create a proposal document for enum support. ([\#6327](https://github.com/gpuweb/gpuweb/pull/6327))  
* fragment\_depth [spec PR \#6299](%20https://github.com/gpuweb/gpuweb/pull/6299%20)   
  * CTS tests have landed  
    * validation: [Add frag\_depth validation tests. cts\#4679](https://github.com/gpuweb/cts/pull/4679)  
    * execution [Add frag\_depth qualifier execution test cts\#4689](https://github.com/gpuweb/cts/pull/4689)

# Timebox (until XX:10)

## [PR \#5610](https://github.com/gpuweb/gpuweb/pull/5610) Atomic vec2u wording approved by editors

* CTS has landed. [https://github.com/gpuweb/cts/pull/4662](https://github.com/gpuweb/cts/pull/4662)

# Discussions

## WGSL vs API dependent feature requirements [\#6347](https://github.com/gpuweb/gpuweb/issues/6347)

* AB: Noticed when reviewing devrel post for subgroup\_size\_control, that in WGSL you have to enable both extensions but in API you do not. Feels inconsistent. No need to force users to enable all the features. So for consistency we could relax this and treat as a bugfix and auto-enable subgroups.  
* JB: \+1s from Mike and Mozilla  
* JB: No conditional compilation, unlikely that auto-enabling a feature would cause new errors to be reported.  
* LM: WESL has experimented with conditional compilation, and it’s popular. Does that change anything?  
* JB: Conditions on which features are enabled?  
* LB: Conditions to determine which features *are* enabled.  
* JB: Other way around is an issue. Enabling one feature might unexpectedly enable another code path that is based on a different feature.  
* LM: As long as people in this situation trigger the enable off the condition then all should be fine.  
* JB: This is @if proposal?  
* LM: Yes.  
* AB: Will make a PR to modify text for subgroup\_size\_control to say that it auto-enables subgroups, and we will modify our implementation to do so.  
* AB: Will also modify the subgroup matrix proposal to do the same.

## Milestone 2 and Milestone 3

* JB: Let’s rank everything\!  
* GitHub Project: [WGSL agenda priorities](https://github.com/orgs/gpuweb/projects/7/views/1)  
* [Milestone 2 issues](https://github.com/gpuweb/gpuweb/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Milestone%202%22%20-label%3Acopyediting%20-label%3A%22wgsl%20resolved%22%20-label%3Awgsl)  
* [Milestone 3 issues](https://github.com/gpuweb/gpuweb/issues?q=is%3Aissue%20state%3Aopen%20milestone%3A%22Milestone%203%22%20-label%3Acopyediting%20-label%3A%22wgsl%20resolved%22%20-label%3Awgsl)  
* TODO: file an issue for “implicit bindgroup layout” [https://github.com/gpuweb/gpuweb/blob/main/proposals/bindless-filterability-validation.md](https://github.com/gpuweb/gpuweb/blob/main/proposals/bindless-filterability-validation.md) ; split it out from explicit bindgroup layout in [\#5353](https://github.com/gpuweb/gpuweb/issues/5353).  James created [\#6364](https://github.com/gpuweb/gpuweb/issues/6364)