# Bitbucket to GitHub Migration Report

**Migration Date:** 2025-11-08 12:15:02
**Source:** Bitbucket `kloostermannerflab/falcon-fklab-extensions`
**Destination:** GitHub `falcon-eyrie/falcon-fklab-extensions`

## Executive Summary

- **Total Issues Migrated:** 45
  - Real Issues: 45
  - Placeholders: 0
- **Total Pull Requests Processed:** 35
  - Migrated: 35
  - As GitHub PRs: 5
  - As GitHub Issues: 30
- **Total Attachments:** 1

## Table of Contents

1. [Issues Migration](#issues-migration)
   - [Issue Types](#issue-types)
2. [Pull Requests Migration](#pull-requests-migration)
3. [Milestones](#milestones)
4. [User Mapping](#user-mapping)
5. [Attachment Handling](#attachment-handling)
6. [Link Rewriting](#link-rewriting)
7. [Migration Statistics](#migration-statistics)

---

## Issues Migration

**Total Issues:** 45

| BB # | GH # | Title | Reporter | State | Kind | Comments | Attachments | Links | Remarks |
|------|------|-------|----------|-------|------|----------|-------------|-------|---------|
| [#1](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/1/decouple-input-output-devices-from) | [#1](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/1) | Decouple input/output devices from processors | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#2](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/2/fix-absolute-value-misused-in-ripple) | [#2](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/2) | Fix absolute value misused in ripple detector | marine chaput | new | bug | 0 | 0 | 0 | - |
| [#3](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/3/update-processors-to-make-use-of-the) | [#3](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/3) | Update  processors to make use of the processor te... | marine chaput | on hold | enhancement | 0 | 0 | 0 | - |
| [#4](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/4/burst-detector) | [#4](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/4) | Burst Detector | marine chaput | closed | bug | 2 | 0 | 1 | - |
| [#5](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/5/digital-output) | [#5](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/5) | Digital output | marine chaput | closed | proposal | 2 | 0 | 2 | - |
| [#6](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/6/event-filter) | [#6](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/6) | Event filter | marine chaput | closed | bug | 4 | 0 | 1 | - |
| [#7](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/7/spikedetector-states-should-be) | [#7](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/7) | SpikeDetector states should be ReadableState | Fabian Kloosterman | closed | bug | 3 | 0 | 3 | - |
| [#8](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/8/remove-underscore-in-option-name-from-yaml) | [#8](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/8) | Remove underscore in option name from yaml file | marine chaput | resolved | task | 1 | 0 | 0 | - |
| [#9](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/9/uniformize-variable-name-with-the-unity-at) | [#9](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/9) | Uniformize variable name with the unity at the end | marine chaput | resolved | task | 2 | 0 | 0 | - |
| [#10](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/10/processor-not-yet-port-from-old-falcon-to) | [#10](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/10) | Processor not yet port from old falcon to this ver... | marine chaput | new | task | 5 | 0 | 5 | - |
| [#11](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/11/nlxparser-nlxpurereader-dispatcher) | [#11](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/11) | nlxparser, nlxpurereader, dispatcher | marine chaput | resolved | enhancement | 3 | 0 | 0 | - |
| [#12](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/12/videotrackerreader) | [#12](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/12) | videotrackerreader, videotrackdatafilestreamer, be... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#13](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/13/decoder-behaviorestimator-replayidentifier) | [#13](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/13) | decoder, behaviorestimator, replayidentifier, like... | marine chaput | new | enhancement | 2 | 0 | 0 | - |
| [#14](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/14/spikestreamer-likelihooddatafilestreamer) | [#14](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/14) | spikestreamer, likelihooddatafilestreamer, behavio... | marine chaput | new | enhancement | 1 | 0 | 0 | - |
| [#15](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/15/others-processors-eventconverter) | [#15](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/15) | others processors : Eventconverter, serialoutput | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#16](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/16/change-eventsync-for-eventlogger) | [#16](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/16) | Change EventSync for EventLogger | marine chaput | closed | enhancement | 3 | 0 | 3 | - |
| [#17](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/17/more-cleanly-separate-data-type-from-data) | [#17](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/17) | More cleanly separate data type from data | Fabian Kloosterman | resolved | proposal | 1 | 0 | 0 | - |
| [#18](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/18/simplify-handling-and-validation-of) | [#18](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/18) | Simplify handling and validation of processor opti... | Fabian Kloosterman | closed | proposal | 1 | 0 | 2 | - |
| [#19](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/19/openephysreader) | [#19](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/19) | openephysreader | Fabian Kloosterman | new | enhancement | 3 | 0 | 0 | - |
| [#20](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/20/replace-add-the-npy-library-with-a-library) | [#20](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/20) | Replace/add the npy library with a library reading... | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#21](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/21/review-use-of-source-and-hardware) | [#21](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/21) | review use of source and hardware timestamp in dat... | Fabian Kloosterman | new | task | 1 | 0 | 0 | - |
| [#22](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/22/refactor-serial-output-processor) | [#22](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/22) | refactor serial output processor | marine chaput | closed | enhancement | 1 | 0 | 2 | - |
| [#23](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/23/neuropixels-portage) | [#23](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/23) | Neuropixels portage | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#24](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/24/zmq-serializer-node-stream-data-format) | [#24](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/24) | ZMQ serializer node - stream data format | marine chaput | resolved | enhancement | 6 | 0 | 0 | - |
| [#25](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/25/distributor-accept-range-in-channelmap) | [#25](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/25) | distributor - accept range in channelmap | marine chaput | resolved | enhancement | 5 | 0 | 1 | - |
| [#26](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/26/add-a-feature-datatype) | [#26](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/26) | Add a feature datatype | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#27](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/27/improve-spikedata-spikedetector) | [#27](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/27) | improve spikedata/spikedetector | marine chaput | resolved | enhancement | 1 | 0 | 0 | - |
| [#28](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/28/eventdelayed-rename-options-schema) | [#28](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/28) | EventDelayed : Rename options schema | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#29](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/29/eventdelayed-create-separate-tool-to-demo) | [#29](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/29) | EventDelayed: Create separate tool to demo process... | marine chaput | new | bug | 0 | 0 | 0 | - |
| [#30](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/30/move-channelvalidity-implementation-out-of) | [#30](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/30) | Move channelvalidity implementation out of spikeda... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#31](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/31/openephyszmq-multichannel-generated-in) | [#31](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/31) | OpenEphysZMQ - multichannel generated in output ar... | marine chaput | resolved | bug | 11 | 0 | 0 | - |
| [#32](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/32/data-type-system-improvements) | [#32](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/32) | Data type system improvements | Fabian Kloosterman | closed | enhancement | 1 | 0 | 2 | - |
| [#33](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/33/dsp-lib-filter-add-a-process_channel) | [#33](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/33) | dsp lib filter: add a process_channel / process_sa... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#34](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/34/add-methods-to-retrieve-data-type-and-data) | [#34](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/34) | Add methods to retrieve data type and data name fr... | Fabian Kloosterman | resolved | enhancement | 0 | 0 | 0 | - |
| [#35](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/35/channellist-lib-read-write-in-the-yaml) | [#35](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/35) | channellist lib : Read/write in the yaml format as... | marine chaput | new | bug | 0 | 0 | 0 | - |
| [#36](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/36/distributor-add-a-splitter-mode) | [#36](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/36) | Distributor : add a splitter mode | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#37](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/37/columnstype-implement-filter_by-method) | [#37](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/37) | ColumnsType - Implement filter_by method | marine chaput | resolved | enhancement | 2 | 0 | 0 | - |
| [#38](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/38/columntype-add-a-data-packet-label-valable) | [#38](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/38) | ColumnType - add a data packet label valable for o... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#39](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/39/openephyszmq-add-optional-clock) | [#39](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/39) | OpenEphysZMQ - add optional clock synchronization | marine chaput | new | enhancement | 1 | 0 | 0 | - |
| [#40](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/40/release-plan) | [#40](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/40) | Release Plan | marine chaput | resolved | task | 1 | 0 | 0 | - |
| [#41](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/41/nlxreader-packets-received-but-seen-as) | [#41](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/41) | NlxReader packets received but seen as invalid | Unknown (deleted use | new | bug | 8 | 1 | 2 | - |
| [#42](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/42/event-trigger-lockout-time-not-working-in) | [#42](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/42) | Event trigger lockout time not working in ontime m... | marine chaput | resolved | bug | 0 | 0 | 0 | - |
| [#43](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/43/add-an-option-to-transform-the-timestamps) | [#43](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/43) | Add an option to transform the timestamps from sap... | marine chaput | new | enhancement | 0 | 0 | 0 | - |
| [#44](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/44/add-a-ttl-sink-processor) | [#44](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/44) | Add a TTL sink processor | marine chaput | new | enhancement | 1 | 0 | 0 | - |
| [#45](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/45/falcon-output-for-open-ephys-processor) | [#45](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/45) | Falcon output for open ephys processor | marine chaput | new | enhancement | 0 | 0 | 0 | - |

### Issue Types

**Unique Issue Types Found:** 4

**Issue Types:**

- **bug**: 9 issues
- **enhancement**: 28 issues
- **proposal**: 3 issues
- **task**: 5 issues

**Issue Type Mapping Summary:**

- **Using native GitHub issue types:** 45 issues
- **Using labels (fallback):** 0 issues
- **No type specified:** 0 issues

**Successfully mapped to native GitHub types:**

- **enhancement** (28 issues) → GitHub type **Feature**
- **bug** (9 issues) → GitHub type **Bug**
- **proposal** (3 issues) → GitHub type **Feature**
- **task** (5 issues) → GitHub type **Task**

**Note:** Use these types in your `issue_type_mapping` configuration to map to GitHub issue types.

---

## Pull Requests Migration

**Total Pull Requests:** 35

| BB PR # | GH # | Type | Title | Author | State | Source → Dest | Comments | Links | Remarks |
|---------|------|------|-------|--------|-------|---------------|----------|-------|---------|
| [PR #1](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/1) | [Issue #46](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/46) | Issue | Issue3 inheritance from sink and source ... | marine chaput | DECLINED | `issue3_inherita` → `master` | 4 | 1 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #2](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/2) | [Issue #47](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/47) | Issue | Issue17 separate datatype and data | Fabian Kloosterman | MERGED | `issue17-separat` → `master` | 9 | 2 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #3](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/3) | [Issue #48](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/48) | Issue | Change the way to create shared states | marine chaput | MERGED | `developement_V1` → `master` | 2 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #4](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/4) | [Issue #49](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/49) | Issue | Issue18 validated options (WIP) | Fabian Kloosterman | MERGED | `issue18-validat` → `master` | 17 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #5](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/5) | [Issue #50](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/50) | Issue | Issue11 port nlx processors | Fabian Kloosterman | MERGED | `issue11-port_nl` → `master` | 21 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #6](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/6) | [Issue #51](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/51) | Issue | Issue15 portage processors | marine chaput | MERGED | `issue15-portage` → `master` | 39 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #7](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/7) | [Issue #52](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/52) | Issue | spikestreamer, likelihooddatafilestreame... | marine chaput | DECLINED | `issue14-test_st` → `master` | 26 | 0 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #8](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/8) | [Issue #53](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/53) | Issue | Issue19 openephysreader processor | marine chaput | DECLINED | `issue19-openeph` → `master` | 4 | 0 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #9](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/9) | [Issue #54](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/54) | Issue | Ripple generator processor | marine chaput | MERGED | `ripple_generato` → `master` | 16 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #10](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/10) | [Issue #55](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/55) | Issue | Issue22 refactor serial output processor | marine chaput | MERGED | `issue22-refacto` → `master` | 40 | 1 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #11](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/11) | [PR #56](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/56) | PR | Unity test | marine chaput | OPEN | `unity_test` → `master` | 7 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |
| [PR #12](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/12) | [Issue #57](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/57) | Issue | Event2State processor | marine chaput | MERGED | `Event2State_pro` → `master` | 4 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #13](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/13) | [Issue #58](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/58) | Issue | Issue23 Neuropixels portage | marine chaput | MERGED | `issue23_Neuropi` → `develop` | 73 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #14](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/14) | [Issue #59](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/59) | Issue | add ripple detection disabled in ripple_... | marine chaput | DECLINED | `add_post_stimul` → `master` | 11 | 0 | Migrated as GitHub Issue<br>Original PR was declined<br>One or both branches do not exist on GitHub |
| [PR #15](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/15) | [Issue #60](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/60) | Issue | change to use the ValueMap and Vector op... | marine chaput | DECLINED | `make_use_of_opt` → `master` | 2 | 0 | Migrated as GitHub Issue<br>Original PR was declined<br>One or both branches do not exist on GitHub |
| [PR #16](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/16) | [Issue #61](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/61) | Issue | New serializer including data type / for... | marine chaput | MERGED | `issue24_stream_` → `develop` | 64 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #17](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/17) | [Issue #62](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/62) | Issue | Neuropixels spike detection | marine chaput | DECLINED | `Neuropixels_spi` → `issue23_Neuropi` | 18 | 0 | Migrated as GitHub Issue<br>Original PR was declined<br>One or both branches do not exist on GitHub |
| [PR #18](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/18) | [Issue #63](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/63) | Issue | modify spikedetector to add channel info... | marine chaput | DECLINED | `detect_multiple` → `develop` | 8 | 0 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #19](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/19) | [Issue #64](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/64) | Issue | add slope filter | marine chaput | MERGED | `add_slope_filte` → `develop` | 39 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #20](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/20) | [Issue #65](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/65) | Issue | Add a ChannelList object for automatic c... | marine chaput | MERGED | `issue25_accept_` → `develop` | 41 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #21](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/21) | [Issue #66](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/66) | Issue | Issue26 add feature datatypes | marine chaput | MERGED | `issue26_add_fea` → `develop` | 133 | 2 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #22](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/22) | [Issue #67](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/67) | Issue | Hotfeature add new lockout stim period | marine chaput | MERGED | `hotfeature_add_` → `release-1.3.0` | 20 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #23](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/23) | [Issue #68](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/68) | Issue | Follow modif Falcon-core PR 40 | marine chaput | MERGED | `follow_modif_sl` → `develop` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #24](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/24) | [Issue #69](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/69) | Issue | add an revert option in the spike detect... | marine chaput | MERGED | `add_reverse_opt` → `develop` | 38 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge<br>One or both branches do not exist on GitHub |
| [PR #25](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/25) | [Issue #70](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/70) | Issue | Issue32 datatype improvements | marine chaput | MERGED | `issue32-datatyp` → `develop` | 9 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #26](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/26) | [Issue #71](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/71) | Issue | Add static methods to retrieve data type... | Fabian Kloosterman | MERGED | `issue34-data-ty` → `develop` | 4 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #27](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/27) | [Issue #72](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/72) | Issue | Distribution over slots instead of ports | marine chaput | MERGED | `issue36_add_spl` → `develop` | 27 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #28](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/28) | [Issue #73](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/73) | Issue | Issue37 filter by implementation | marine chaput | DECLINED | `issue37_filter_` → `develop` | 4 | 0 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #29](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/29) | [Issue #74](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/74) | Issue | add a data stream label | marine chaput | MERGED | `issue38_add_dat` → `develop` | 17 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #30](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/30) | [PR #75](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/75) | PR | Add expand option + switch the columns/s... | marine chaput | OPEN | `utilities_for_d` → `develop` | 34 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |
| [PR #31](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/31) | [Issue #76](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/76) | Issue | handle missing packets | marine chaput | MERGED | `improve_openeph` → `develop` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was merged - safer as issue to avoid re-merge |
| [PR #32](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/32) | [PR #77](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/77) | PR | add TTL sink processor (oe / cheetah sys... | marine chaput | OPEN | `issue44_neuraly` → `develop` | 13 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |
| [PR #33](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/33) | [Issue #78](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/78) | Issue | add transform in second timestamps | marine chaput | DECLINED | `issue43_transfo` → `release-1.3.0` | 3 | 0 | Migrated as GitHub Issue<br>Original PR was declined |
| [PR #34](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/34) | [PR #79](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/79) | PR | Update oe 6 | marine chaput | OPEN | `update_oe_6` → `develop` | 8 | 1 | Migrated as GitHub PR<br>Branches exist on GitHub |
| [PR #35](https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/35) | [PR #80](https://github.com/falcon-eyrie/falcon-fklab-extensions/pull/80) | PR | Add openmp library | marine chaput | OPEN | `add_openmp_libr` → `develop` | 2 | 0 | Migrated as GitHub PR<br>Branches exist on GitHub |

---

## Milestones

**Total Milestones Processed:** 2
  - Created on GitHub: 2
  - Already Existed (Duplicates): 0

| Name | GitHub # | State | Due Date | Description | Remarks |
|------|----------|-------|----------|-------------|---------|
| v1.0 | #1 | open | None | None | Created successfully |
| v2.0 | #2 | open | None | None | Created successfully |

---

## User Mapping

**Total Users Processed:** 10
  - Successfully Mapped: 5
  - Failed Mappings: 5

| Bitbucket User | GitHub User | Success | Timestamp | Reason |
|----------------|-------------|---------|-----------|--------|
| Davide Ciliberti | dcili | ✅ | 2025-11-08 12:15:02 | Mapped successfully |
| Fabian Kloosterman | fkloosterman | ✅ | 2025-11-08 12:15:02 | Mapped successfully |
| fkloosterman | fkloosterman | ✅ | 2025-11-08 12:15:02 | Mapped successfully |
| Fabian | fkloosterman | ✅ | 2025-11-08 12:15:02 | Mapped successfully |
| Hugo Bohy | N/A | ❌ | 2025-11-08 12:15:02 | No GitHub user found or invalid mapping |
| James Collier | N/A | ❌ | 2025-11-08 12:15:02 | No GitHub user found or invalid mapping |
| Luca La Fisca | N/A | ❌ | 2025-11-08 12:15:02 | No GitHub user found or invalid mapping |
| Unknown (deleted user) | N/A | ❌ | 2025-11-08 12:15:02 | No GitHub user found or invalid mapping |
| marine chaput | MarineChap | ✅ | 2025-11-08 12:15:02 | Mapped successfully |
| thpar | N/A | ❌ | 2025-11-08 12:15:02 | No GitHub user found or invalid mapping |

### Recommendations for Failed Mappings

For users that failed to map:
- Verify that the GitHub user exists and is spelled correctly in the mapping configuration.
- Check if the user has a GitHub account and update the mapping accordingly.
- For account IDs, ensure they are resolved to usernames via API lookup.
- Consider manual intervention: Create GitHub accounts or update mappings in the configuration file.

---

## Attachment Handling

**Total Attachments Processed:** 6
  - Successfully Uploaded: 0
  - Require Manual Upload: 6

| File Path | Size | Type | Uploaded | Target URL | Found In | Error/Instructions |
|-----------|------|------|----------|------------|----------|---------------------|
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/falcon.g3log.20220905-095135.log | Unknown | Unknown | ❌ | - | Issue #41 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/532260220-ripple_test.gif | Unknown | Unknown | ❌ | - | PR #9 Comment #1 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/1493189656-ripples_with_noise.gif | Unknown | Unknown | ❌ | - | PR #9 Comment #1 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/2718551984-ripples_non_synchro.gif | Unknown | Unknown | ❌ | - | PR #9 Comment #1 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/688155884-image.png | Unknown | Unknown | ❌ | - | PR #13 | - |
| /home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/1668198761-streaminfograph.png | Unknown | Unknown | ❌ | - | PR #29 Comment #3 | - |

### Manual Upload Instructions

For attachments requiring manual upload:
1. Locate the file in the attachments directory (e.g., `attachments_temp/`).
2. Navigate to the corresponding GitHub issue.
3. Drag and drop the file into the comment box to upload and embed it.
4. If size limits are encountered, consider compressing the file or splitting large attachments.

### Errors Encountered

- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/falcon.g3log.20220905-095135.log**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/532260220-ripple_test.gif**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/1493189656-ripples_with_noise.gif**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/2718551984-ripples_non_synchro.gif**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/688155884-image.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue
- **/home/fakl/migration/migration_final/migrate/kloostermannerflab_falcon-fklab-extensions/attachments_temp/1668198761-streaminfograph.png**: -
  - Suggested Resolution: Drag and drop to GitHub issue

---

## Link Rewriting

**Total Links and Mentions Processed:** 149
  - Successfully Rewritten: 138
  - Failed Rewrites: 11

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/9/decouple-input-output-devices-from | https://bitbucket.org/kloostermannerflab/falcon-core/issues/9/decouple-input-output-devices-from | cross_repo_link | detected | Issue #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/16/fix-absolute-value-misused-in-ripple | https://bitbucket.org/kloostermannerflab/falcon-core/issues/16/fix-absolute-value-misused-in-ripple | cross_repo_link | detected | Issue #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #4 |
| #4 | #4 | short_issue_ref | mapped | Issue #4 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #5 |
| #1 | #1 | short_issue_ref | mapped | Issue #5 Comment #1 |
| #5 | #5 | short_issue_ref | mapped | Issue #5 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #6 |
| #6 | #6 | short_issue_ref | mapped | Issue #6 Comment #3 |
| #7 | #7 | short_issue_ref | mapped | Issue #7 Comment #1 |
| #7 | #7 | short_issue_ref | mapped | Issue #7 Comment #2 |
| #7 | #7 | short_issue_ref | mapped | Issue #7 Comment #3 |
| #12 | #12 | short_issue_ref | mapped | Issue #10 |
| #11 | #11 | short_issue_ref | mapped | Issue #10 |
| #13 | #13 | short_issue_ref | mapped | Issue #10 |
| #14 | #14 | short_issue_ref | mapped | Issue #10 |
| #15 | #15 | short_issue_ref | mapped | Issue #10 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #10 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #10 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #10 Comment #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #14 Comment #1 |
| #16 | #16 | short_issue_ref | mapped | Issue #16 Comment #1 |
| #16 | #16 | short_issue_ref | mapped | Issue #16 Comment #2 |
| #16 | #16 | short_issue_ref | mapped | Issue #16 Comment #3 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12 | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12 | cross_repo_link | detected | Issue #17 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/30/simplify-handling-and-validation-of | https://bitbucket.org/kloostermannerflab/falcon-core/issues/30/simplify-handling-and-validation-of | cross_repo_link | detected | Issue #18 |
| #18 | #18 | short_issue_ref | mapped | Issue #18 Comment #1 |
| pull request #4 | [#49](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/49) *(was BB PR `#4`)* | pr_ref | mapped | Issue #18 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #19 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #19 Comment #2 |
| #22 | #22 | short_issue_ref | mapped | Issue #22 Comment #1 |
| pull request #10 | [#55](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/55) *(was BB PR `#10`)* | pr_ref | mapped | Issue #22 Comment #1 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #24 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | Issue #24 Comment #3 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | Issue #24 Comment #4 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #25 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/commits/e5263d2370793e51edb820aa9a64f8c9f610811e | https://github.com/falcon-eyrie/falcon-fklab-extensions/commit/e5263d2370793e51edb820aa9a64f8c9f610811e | commit_link | mapped | Issue #25 Comment #5 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #31 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/63/ | https://bitbucket.org/kloostermannerflab/falcon-core/issues/63/ | cross_repo_link | detected | Issue #32 |
| #32 | #32 | short_issue_ref | mapped | Issue #32 Comment #1 |
| pull request #25 | [#70](https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/70) *(was BB PR `#25`)* | pr_ref | mapped | Issue #32 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/65 | https://bitbucket.org/kloostermannerflab/falcon-core/issues/65 | cross_repo_link | detected | Issue #34 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | Issue #41 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions | [falcon-fklab-extensions](https://github.com/falcon-eyrie/falcon-fklab-extensions) | repo_home_link | mapped | Issue #41 Comment #5 |
| #3 | #3 | short_issue_ref | mapped | PR #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12 | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12 | cross_repo_link | detected | PR #2 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/7/spikedetector-states-should-be | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/7 | issue_link | mapped | PR #2 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #2 Comment #1 |
| #7 | #7 | short_issue_ref | mapped | PR #2 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/10 | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/10 | cross_repo_link | detected | PR #3 |
| #16 | #16 | short_issue_ref | mapped | PR #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #4 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #4 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #4 Comment #4 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/18 | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/18 | cross_repo_link | detected | PR #4 Comment #6 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #5 Comment #4 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #5 Comment #5 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #5 Comment #10 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #5 Comment #11 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #5 Comment #12 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #6 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #6 Comment #15 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #6 Comment #23 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #6 Comment #30 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #6 Comment #31 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #6 Comment #32 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #7 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #7 Comment #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #9 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #9 Comment #1 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #9 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #9 Comment #4 |
| #22 | #22 | short_issue_ref | mapped | PR #10 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #7 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #10 Comment #14 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #10 Comment #15 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #10 Comment #16 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #10 Comment #18 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #13 Comment #15 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #13 Comment #24 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #13 Comment #25 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #13 Comment #26 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #13 Comment #27 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #13 Comment #28 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #13 Comment #29 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #13 Comment #30 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #13 Comment #31 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #14 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/38/new-flatbuffer-serializer | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/38/new-flatbuffer-serializer | cross_repo_link | detected | PR #16 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #4 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #6 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #6 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #9 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #9 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #11 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #11 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #18 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #18 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #21 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #22 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #24 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #29 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #31 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #32 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #33 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #16 Comment #34 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #40 |
| @{5eb175a796bbcb0b8571ad64} | **James Collier** *(Bitbucket user, no GitHub account)* | mention | unmapped | PR #16 Comment #42 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #16 Comment #49 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #19 Comment #20 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #19 Comment #21 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #19 Comment #23 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #20 Comment #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/src/master/lib/utilities/string.ipp#lines-20 | https://bitbucket.org/kloostermannerflab/falcon-core/src/master/lib/utilities/string.ipp#lines-20 | cross_repo_link | detected | PR #20 Comment #12 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #20 Comment #18 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #20 Comment #28 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #20 Comment #29 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #20 Comment #30 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #1 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #18 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #70 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #71 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #72 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #73 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #74 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #75 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #79 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #80 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #82 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #83 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #85 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #86 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #87 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #88 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #91 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/issues/33/dsp-lib-filter-add-a-process_channel | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/33 | issue_link | mapped | PR #21 Comment #92 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #21 Comment #92 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #93 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #21 Comment #94 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #22 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #22 Comment #5 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/40/refactor-slotin-class | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/40/refactor-slotin-class | cross_repo_link | detected | PR #23 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/2 | https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/2 | cross_repo_link | detected | PR #24 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #1 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #15 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #16 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #24 Comment #17 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #24 Comment #18 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #19 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #20 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #24 Comment #21 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #22 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #24 Comment #24 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #24 Comment #25 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/44/add-a-stream-name-in-the-streaminfo-object | https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/44/add-a-stream-name-in-the-streaminfo-object | cross_repo_link | detected | PR #29 Comment #2 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #29 Comment #2 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #29 Comment #3 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #30 Comment #6 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #30 Comment #8 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #30 Comment #9 |
| @{5d80e691b29eab0c3cba6a2e} | @MarineChap | mention | mapped | PR #30 Comment #10 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #30 Comment #11 |
| https://bitbucket.org/kloostermannerflab/falcon-fklab-extensions/pull-requests/30/add-expand-option-switch-the-columns | https://github.com/falcon-eyrie/falcon-fklab-extensions/issues/75 | pr_link | mapped | PR #34 |
| @{557058:c250d1e9-df76-4236-bc2f-a98d056b56b5} | @fkloosterman | mention | mapped | PR #34 Comment #1 |

### Manual Update Instructions

For links that failed to rewrite:
- **Internal Links**: Search for the original Bitbucket issue/PR number in the GitHub repository and replace with the new GitHub link.
- **External Links**: Verify if the external resource still exists and update the URL if necessary.
- **User Mentions**: Ensure the user mapping is correct; update mentions to the corresponding GitHub usernames.
- Use search and replace tools in GitHub or scripts to bulk update failed rewrites.

---

## Migration Statistics

### Issues

- Total issues processed: 45
- Real issues: 45
- Placeholder issues: 0
- Open issues: 20
- Closed issues: 25
- Total comments: 76
- Total attachments: 1

### Pull Requests

- Total PRs processed: 35
- Migrated as GitHub PRs: 5
- Migrated as GitHub Issues: 30
  - Due to merged/closed state: 21
  - Due to missing branches: 0
- Total PR comments: 763

### Pull Request States

- DECLINED: 9
- MERGED: 21
- OPEN: 5

---

## Notes

- All issues maintain their original numbering from Bitbucket (with placeholders for gaps)
- Pull requests share the same numbering sequence as issues on GitHub
- Merged/closed PRs were migrated as issues to avoid re-merging code
- Original metadata (dates, authors, URLs) are preserved in issue/PR descriptions
- All comments include original author and timestamp information
**Migration completed:** 2025-11-08 12:15:02

---

*This report was automatically generated by the Bitbucket to GitHub migration script.*

# Cross-repository Links

| Original | Rewritten | Type | Reason | Found In |
|----------|-----------|------|--------|----------|
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/9/decouple-input-output-devices-from | https://github.com/falcon-eyrie/falcon-core/issues/9 | issue_link | mapped | Issue #1 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/16/fix-absolute-value-misused-in-ripple | https://github.com/falcon-eyrie/falcon-core/issues/16 | issue_link | mapped | Issue #2 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12 | [falcon-core PR #12](https://github.com/falcon-eyrie/falcon-core/pull/84) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12))* | cross_repo_link | mapped | Issue #17 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/30/simplify-handling-and-validation-of | https://github.com/falcon-eyrie/falcon-core/issues/30 | issue_link | mapped | Issue #18 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/63/ | https://github.com/falcon-eyrie/falcon-core/issues/63 | issue_link | mapped | Issue #32 |
| https://bitbucket.org/kloostermannerflab/falcon-core/issues/65 | https://github.com/falcon-eyrie/falcon-core/issues/65 | issue_link | mapped | Issue #34 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12 | [falcon-core PR #12](https://github.com/falcon-eyrie/falcon-core/pull/84) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/12))* | cross_repo_link | mapped | PR #2 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/10 | [falcon-core PR #10](https://github.com/falcon-eyrie/falcon-core/pull/82) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/10))* | cross_repo_link | mapped | PR #3 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/38/new-flatbuffer-serializer | [falcon-core PR #38](https://github.com/falcon-eyrie/falcon-core/pull/110) *(was [Bitbucket](https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/38/new-flatbuffer-serializer))* | cross_repo_link | mapped | PR #16 |
| https://bitbucket.org/kloostermannerflab/falcon-core/pull-requests/40/refactor-slotin-class | https://github.com/falcon-eyrie/falcon-core/pull/112 | cross_repo_link | mapped | PR #23 |
| https://bitbucket.org/kloostermannerflab/falcon-decoding-extensions/pull-requests/2 | https://github.com/falcon-eyrie/falcon-decoding-extensions/pull/6 | cross_repo_link | mapped | PR #24 |
