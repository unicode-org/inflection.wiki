# 2026-10-20

* Discuss recent PRs
   * ICU upgrade
   * Multi dictionary support, including DMLex integration
   * Release 0.3 soon after ICU is upgraded.
   * Maybe the rest

# 2026-09-15

* Discuss lexicon format based on [research doc](https://docs.google.com/document/d/1xeKiSIWAwFBDhaLs3MOYyj05xmWGa3Q4fIVgtPcq9Oc/edit?usp=sharing&resourcekey=0-DmUnyMd6ei5nLWfnVDVXcQ)

# 2026-08-18

* Design custom dictionary & non-wikidata imports
* Filtering out redundancy of lexical dictionaries (e.g. phrases and compound words).
* Reformat codebase with clang-format to avoid formatting diffs in the future?
  * Add CI/format on merge?
* Inflection 0.3 release (once ICU 79 is out) - decided
* Pending PRs

# 2026-07-21

* Design custom dictionary & non-wikidata imports
* Summary of [recent changes](https://github.com/unicode-org/inflection/commit/c9f791f89088ea8f31e2a304d5e9a90dc222a3f6).
* Inflection 0.2
  * When? It depends on next ICU/CLDR release for no test warnings.
  * Plan to fix FIXME and TODO issues? Majority of FIXME issues are Wikidata related.
  * What changes should be included?
  * Platform and package support?
  * Get [MF2](https://github.com/unicode-org/message-format-wg) feedback?
* Inflection 1.0
  * What are the conditions for this release?
  * Is the API surface complete? Should it be stable/frozen at this version?
  * Is MF2 support sufficient?
  * Language coverage?
  * Is the current data coverage sufficient to use?
    * units, month names, day names
    * other words?
* Share release plans and functionality with ICU, CLDR, and Message Format committees?
* Share information in Unicode Workshop or UTC?
* [ICU-23453](https://unicode-org.atlassian.net/browse/ICU-23453) ICU does not have comprehensive GrammaticalCase values

# 2026-06-16

* Marisa trie is flagged as non-secure in some use cases
* Handling use case of "turn on Pershing street", "skreni na ulicu Persing" - assume that proper name is already in correct form, how to get to the "street", "ulicu"...
* How to handle city names, e.g. Vatican city
* Any other updates

# 2026-05-19

* Memory alignment issue
   * Also see [ICU4X solution](https://github.com/unicode-org/icu4x/blob/main/utils/zerovec/design_doc.md#comparison-to-rkyv)
   * Memcpy also solves the problem with minimal to none performance issues
* Exception handling - should we add non-exception factory methods that return StatusOr.
   * Another option is to have non-exception wrappers somewhere
   * C API is too restrictive for modern development
* New code donation status

# 2026-04-21

Meeting canceled.

# 2026-1-20

* Google Summer of Code
* MF2 integration issues.
   * [Support quantify in icu::message2](https://github.com/unicode-org/inflection/issues/183)
   * [Support text transformations in icu::message2](https://github.com/unicode-org/inflection/issues/184)
   * [Support lists in icu::message2](https://github.com/unicode-org/inflection/issues/185)
   * [Support the print and speak lines from SpeakableString in icu::message2](https://github.com/unicode-org/inflection/issues/186)
   * [Support SemanticConcept in icu::message2 for custom vocabulary](https://github.com/unicode-org/inflection/issues/187)
   * [Support PronounConcept in icu::message2](https://github.com/unicode-org/inflection/issues/188)

# 2025-12-15

* [Inflection-179](https://github.com/unicode-org/inflection/pull/180): Update ICU dependency and Wikidata processing
* Review audience response to the Unicode Technical Workshop presentation.

# 2025-11-25

Meeting canceled. Thanksgiving week in US.

# 2025-11-11

Go over the UTW [deck](https://docs.google.com/presentation/d/1RGL7WDXdk6DmOd_cdiUutMopCLzLsOkTDyZOidlFBRE/edit?usp=sharing)

# 2025-10-28

Meeting canceled.

# 2025-10-14

* Going over [UTW slides](https://docs.google.com/presentation/d/1RGL7WDXdk6DmOd_cdiUutMopCLzLsOkTDyZOidlFBRE/edit)

# 2025-09-30

* Unicode blog is ready for release (Monday meeting approval)
* Discuss the presentation
* Preposition support and forward looking plans

# 2025-09-02

* Released v0.1
  * Waiting for tutorial for Unicode blog post
* GSoC updates
  * Binary releases for MacOS/Linux done, Windows build research in progress
  * [Malayalam pull request](https://github.com/unicode-org/inflection/pull/138) landed, follow up PR created.
  * Presentations to be done (email sent to mentors and mentees)
* Unicode approved our talk, by Wednesday, August 27
  * George and Nebojša accepted
  * The working title is "Grammatical Agreement with Unicode Inflection"
* Any [PRs](https://github.com/unicode-org/inflection/pulls) to unblock?
* Any [issues](https://github.com/unicode-org/inflection/issues) to discuss?

# 2025-08-19

No meeting, most attendees were no-show

# 2025-08-05

* Handle CI state before releasing 0.1
  * Most of the data/code is in
  * Memory leak in Linux CI is being triggered
* GSoC updates/unblocking
* Any [PRs](https://github.com/unicode-org/inflection/pulls) to unblock?
* Any [issues](https://github.com/unicode-org/inflection/issues) to discuss?

# 2025-07-22

* Permanent meeting time 9am?
* Any [PRs](https://github.com/unicode-org/inflection/pulls) to unblock?
* GSoC status
* Progress on 0.1 update
* UTW topic discussion, George has proposed [the outline](https://docs.google.com/document/d/1THpixMp9lwV7YAb83QVlK6UHigtINI6dVU7464uCtyk/edit?usp=sharing)

# 2025-07-08

* GSoC status (and survey on/after July 14th)
* Progress on 0.1 update
* Arabic/Hebrew update after new Wikidata drop
* Doxygen update
* UTW topic discussion

# 2025-06-24

Meeting cancelled

# 2025-06-10

* GSoC status
* 0.1 status (was legal gating last time)
  * Temporarily remove failing Arabic and Hebrew tests to complete transition of all lexical dictionaries to Wikidata? Good progress, but more work is needed.
  * Legal status of contribution to transition rest of lexical dictionaries to Wikidata.

# 2025-05-27

* GSoC status
* UTW presentation abstract is submitted
* LFS
* Tagging with 0.1 (refresh memory)

# 2025-05-13

* git LFS status (ICU discussion, what can we do on our end)
* GSoC status
* 0.1 release readiness
* Message Format scope inclusion, timing, and location
* Wikidata integration progress update
* Discuss feasibility of https://github.com/unicode-org/inflection/issues/112

# 2025-04-29

* Waiting for LFS budget to reset for CIs
* Discuss code/tests with George
* GSoC status

# 2025-04-15

* CI is disabled on pull requests due to LFS issues. Both CLDR and Inflection filled tickets with GitHub.
* Update on decompounding contribution (approved by nciric)
* Unicode Technology Workshop 2025 presentation, call for presenters is open
* MF2.0 discussion (if Addison is present)

# 2025-04-01

* Status update for [Inflection-37](https://github.com/unicode-org/inflection/issues/37) Support word decompounding for inflecting words
  * Large contribution incoming at some point (larger than initial commit)
* Status update for [switching languages to Wikidata](https://github.com/unicode-org/inflection/wiki/Language-list)
  * Help?
  * Progress made so far
  * Some more templating/importing tools for Wikidata
  * Potential Wikidata donation of 4 Indic languages (and question of how to add them to WD)
* Status update for Google Summer of Code project proposals

# 2025-03-18

* Update from Wikidata meeting on Monday
* Helping GSoC and other volunteers
  * MacOS CI added by future GSoC, some improvements to Ubuntu
* Denny may be around for this meeting:
  * Help with Wikidata submissions for German
  * What is the minimum set of Senses for a new lexeme? (description? or also a link?)
* Prioritize new languages, or steer volunteers to contribute to Wikidata for languages of interest to them?
* Go over issues marked as ["discuss"](https://github.com/unicode-org/inflection/labels/discuss)

# 2025-03-04

* Problems with Wikidata upload, got a warning about incomplete items
  * Should update the tool to include some senses, like description
* GSoC contribution for packaging/release
* Question about availability of this library on iOS (if info is shareable)
* Talk about language progress.
  * Danish and English are done.
  * Spanish is close to done.
  * Norwegian is not wrong.
  * Italian is 1 word away from being done.
  * Portuguese, Swedish, Dutch and Russian have improved, but need more work.
  * French and Turkish may need a lot of customization beyond the scope of Wikidata. How much should we allow?
  * German may be blocked by some conflicting opinions on how Wikidata lexemes should be structured regarding occupations and physical gender.
  * Arabic, Hebrew, and Hindi need a lot of effort.
* Go over issues marked as ["discuss"](https://github.com/unicode-org/inflection/labels/discuss)

# 2025-02-18

* Created Wikidata [upload tool](https://github.com/unicode-org/inflection/blob/main/data/tools/wikidata_upload.py) (based on Denny's script)
* CI optimized, thanks George for the pointer, to use multicore build (2x speedup)
* Supporting data upload to Wikidata - we need to make it simple
   * How do we review the results after the bulk upload?
* How to handle adjectives (align case, number and gender so one can have 3 genders)
   * Keep them together as forms? Split them up by gender into 3 lexemes?
   * [Bruno] better to avoid. We should follow the [Mask definition](https://github.com/google/lexical-masks/tree/master/masks) (see explaination [here](https://www.wikidata.org/wiki/Wikidata:Lexical_Masks))
* Go over issues marked as ["discuss"](https://github.com/unicode-org/inflection/labels/discuss)

# 2025-02-04

* Some lexicons are large, 30+MB. Should we use GitHub's LFS?
* Basic CI is set up, works for Linux build and relies on system ICU (74)
* Supporting data upload to Wikidata - we need to make it simple
   * How do we review the results after the bulk upload?
* Started discussion about use of AI for lexicon generation.
* Created 3 milestones, 0.1, 1.0, Post 1.0. Use them with issues.
* Granted write access to BrunoCartoni (for a language addition/triaging).
  * Let me know if anybody else needs access, and provide your GitHub username.
* Go over issues marked as ["discuss"](https://github.com/unicode-org/inflection/labels/discuss)

# 2025-01-21

* Dependency on CoreFoundation was removed which also fixed the Ubuntu problems.
* Comment on [Wikidata Java PR](https://github.com/unicode-org/inflection/compare/main...grhoten:inflection:main)
* Update on CI
* Steps for first official 0.1 release (should start an issue about that)
* Go over issues marked as ["discuss"](https://github.com/unicode-org/inflection/labels/discuss)

# 2025-01-07
Happy New Year!

* Go over [Ubuntu build](https://github.com/unicode-org/inflection/issues/38)
  * it may require changes to README on how to set up ICU
* Go over open pull request(s)
  * [How-to](https://github.com/unicode-org/inflection/pull/41) needs approval
  * [Adding sr-RS](https://github.com/unicode-org/inflection/pull/40) can now be worked on as the build works/tests run. Need help with dictionary/lexicon to proceed.
* Progress on topics from last meeting
  * Generating lexical data from Wikidata - "Danny to generate data from Wikidata"
  * CoreFoundation depenency removal (timeline?)
    * [Remove the Core Foundation dependency in Morphuntion](https://github.com/unicode-org/inflection/issues/36)
  * Renaming decision waits till Mark is back (he said he will attend)
  * "RG: Doxygen may have issues with licensing, we’ll need to check"

# 2024-12-10
From George:

Some topics for the next meeting will likely include the following:

* Merge the pull request? Who?
* Generating lexical data from Wikidata.  Status?
* Getting someone else to compile the code besides George by following the instructions in the readme.
* What is the minimum set of OSes and compilers to be supported for the initial release. Support anything beyond macOS and Linux with the clang compiler for now?
* Do we keep the CoreFoundation dependency in the C API? If not, the following topics will have to be discussed.
* How should informative error message in exceptions be conveyed?  Use UErrorCode instead and lose the diagnostic information?
* How should a locale be specified? const char *?
* How should a string be specified? const char16_t * with length parameter? The code currently requires C11 as a minimum.
* How should an array or a map of objects be represented?  This is a less trivial of a mapping, but it’s doable.
* Who should make this change?
* Should the project name be renamed?  If so, the following topics will have to be discussed.
* Who is making the change?
* The C API will likely have to change the prefix, if it’s not starting with an m.
* Lots of directories and C++ namespace will have to change too.
* Who should write instructions for adding a new language?  Should it be George with someone else actually adding a language?  When should that be attempted?
* How should documentation be released?  How about doxygen?  What minimum version of doxygen should be supported?  Any other documentation?
* If someone wants to make a breaking API change or grammatical structure change due to a poor decision, before the initial release would be a good time to discuss such topics.  I already made the important modifications for this area.
* Target date for official release.

# 2024-11-26
CANCELED due to Thanksgiving week in the USA.

# 2024-11-12
* Go over the [Apple PR](https://github.com/unicode-org/inflection/pull/35)
* Discuss license

# 2024-10-29
* Status of Apple code contribution - one more approval
* The presentation went well

# 2024-10-15
* Status of Apple code contribution
* Finalizing UTW [presentation](https://docs.google.com/presentation/d/1KDL8SlJPFekOFTkhmj2jEJN4QCg41n7TAzsu-f4OO5k/edit)
* Gaming localization [use case](https://docs.lingoona.com/grammar/examples/)

# 2024-10-01
* Status of Apple code contribution
* Please add your name, position etc to the contributor [slide](https://docs.google.com/presentation/d/1KDL8SlJPFekOFTkhmj2jEJN4QCg41n7TAzsu-f4OO5k/edit#slide=id.g28ad64fdccf_0_5) (slide 16)

# 2024-09-17
* Discuss state of Apple code contribution
* Discuss UTW participation (talk was accepted for 40min session

# 2024-09-02
Canceled due to Labor Day in USA, no agenda

# 2024-08-20
* Status of Apple code contribution
* UTW presentation (discuss abstract, what we want to cover)

# 2024-08-06
Short agenda after the break

* Status of Apple code contribution
* UTW presentation (anybody wants to co-present?)

Nebojša submitted a short abstract to the Unicode organizers:

"Noun inflection is an unsolved problem in message formatting/UI and affects 1.7B users from Slavic, Arabic, Hebrew, Indic and other languages. Most companies deploy UI work arounds that don't sound native or lose personalization available to English users.

I would like to evangelize the new Unicode WG effort and attract contributors, both engineers and linguists to help us scale to as many languages as possible."

# 2024-07-23 CANCELED
Many OOOs, no agenda, see email

# 2024-07-09 CANCELED
Many OOOs, no agenda, see email

# 2024-06-25

Covering Apple contribution (from George's email). These are the main parts of the wrapper.

* https://developer.apple.com/documentation/foundation/inflectionrule
* https://developer.apple.com/documentation/foundation/morphology
* https://developer.apple.com/documentation/foundation/termofaddress
* https://developer.apple.com/documentation/foundation/inflectionconcept
* https://developer.apple.com/documentation/foundation/morphology/pronoun

Here are previous presentations that involve this wrapper code.

* [UTW Automatic Grammar Agreement in Message Formatting](https://www.youtube.com/watch?v=C2e7hYIkqoM)
* [WWDC23: Unlock the power of grammatical agreement | Apple](https://www.youtube.com/watch?v=soqXEv58uSc)

If Kyle joins we can discuss:
* Dictionary & Rules & ML approach
* Check if there's a way to attract NLP students to help scale

# 2024-06-11 (CANCELED - too many OOOs)

Covering Apple contribution (from George's email). These are the main parts of the wrapper.

* https://developer.apple.com/documentation/foundation/inflectionrule
* https://developer.apple.com/documentation/foundation/morphology
* https://developer.apple.com/documentation/foundation/termofaddress
* https://developer.apple.com/documentation/foundation/inflectionconcept
* https://developer.apple.com/documentation/foundation/morphology/pronoun

Here are previous presentations that involve this wrapper code.

* [UTW Automatic Grammar Agreement in Message Formatting](https://www.youtube.com/watch?v=C2e7hYIkqoM)
* [WWDC23: Unlock the power of grammatical agreement | Apple](https://www.youtube.com/watch?v=soqXEv58uSc)

If Kyle joins we can discuss:
* Dictionary & Rules & ML approach
* Check if there's a way to attract NLP students to help scale


# 2024-05-28

* George sent an email about Apple inflection code open-sourcing
* Further discussion about FST & ML (LSTMs)
  * There is a [open source library](https://github.com/google-research/google-research/tree/master/pair_ngram) for FST training
  * LSTM approach with >90% accuracy, [code](https://github.com/CUNY-CL/yoyodyne) & [video/paper](https://aclanthology.org/2024.eacl-long.40/)
* Potential contributors from academia (no solid news here)

# 2024-05-14

* Getting month data from Wikidata (thanks Denny)
  * Lexemes https://w.wiki/A4ya
  * Forms https://w.wiki/A4yg
  * Labels https://w.wiki/A4yq
* Serbian rules PR to showcase more complex rules
* Rule generation using examples
* Multiple results from API - some words can inflect in many ways depending on context (can be done with FSTs with weights), but higher level logic needs to decide which one to use


# 2024-04-30

* Go over [PRs](https://github.com/unicode-org/inflection/pull/)
* Some projects/questions:
  * Expand the lexicon - form1: attr1, attr2; form2: attr1, attr3;...
  * Investigate pulling Wikidata (script)?
  * Use FST model to work with dates in English (CLDR lexicon/dates)
  * Add a more complex example using Pynini (Serbian/Russian?)
  * An interesting quote from the FST book

"In our opinion, finite-state methods still play a central role in speech and language technologies and are not going away any time soon. At Google, the OpenFst and OpenGrm libraries remain absolutely essential for latency-sensitive applications like voice search, automated captions in YouTube, and the Google Assistant. Many Google engineers and linguists working on speech and language processing specialize in WFST algorithms or grammar development.

While we cannot speak to practices elsewhere in the tech industry, Pusateri et al. (2017) reports that the Apple’s Siri assistant uses finite-state grammars—hybridized with a neural network for inverse normalization, i‧e., to convert ASR transcripts to a human-readable form. The powerful Kaldi speech recognition toolkit—widely used by academic researchers uses a WFST decoder, implemented with OpenFst.

Other technologies - including modern neural networks — have begun to encroach on the state of the art for speech technologies, and may ultimately render WFSTs obsolete, but such technologies still struggle to compete on latency, particularly for embedded platforms (e‧g., mobile devices) lacking the specialized hardware needed to support large neural networks."

# 2024-04-16

* Go over [PRs](https://github.com/unicode-org/inflection/pull/)
* Go over next steps, e‧g. how to do inflection.

# 2024-04-02

* Introductions
* Go over the [discussion](https://github.com/unicode-org/inflection/discussions/26)

# 2024-03-19

* Denny present Wikidata
* Review “Issues” and prioritize them

# 2024-03-07

* Introduce members
* Discuss operations, e‧g. meeting cadence/duration
* Discuss goals and non-goals
* Go over issues
* Discuss repository structure
