= Label usage for GitHub projects

This document describes the set of recommended labels and it's meaning.

IMPORTANT: This is work in progress

== General considerations

* I am not considering automatic closing.
For instance, closing an issue pending 'clarifitation' after some time.
If needed we can deal with long issues on a case by case basis.

== Analysis of labesl currently used in _asciidoctor/asciidoctor_

NOTE: The term 'issue' is used as synonymous to 'subject', not as synonymous to problem.

For each label the following properties are defined:

Name:: Name of the label on GitHub
When to use?:: Description of when the label must be applied. Those marked with an `?` are pending clarification.
Is fundamenteal?:: Whether the label should be used across all projects or not
Actions:: How to treat the issue once it's been label
Notes:: Personal notes for discussion

|===
|Name |When to use? |Is fundamental? |Actions |Notes

[[bug]]
|bug
|Malfunctions that should be fixed to comply with the expected behavior
|Yes
|Closed once the corrections have been merged
|

[[duplicate]]
|duplicate
|Duplicated issue
|Yes
|Closed after a reference to the original issue has been added as a comment
|

[[enhancement]]
|enhancement
|Request for improvement: either for a existing feature or a new one
|Yes
|same as <<bug>>, <<hackfest>>, <<infrastructure>>, <<design>>
|

[[clarification]]
|clarification
|Pending of response from creator or other parts
|No
|Keep open until response, then, add appropriate label
|We can remove this, since any unlabeled issue is inherently pending of clarification

[[wontfix]]
|wontfix
|Feature requests that don't align with desired design. Or, in case of malfunction, no solution is available or desired.
|Yes
|Close after clarifying why
|

[[tracking]]
|tracking
|The issue depends on another issue or subject
|Yes
|State the tracked subject on a comment
|

[[compliance]]
|compliance
| ?
|
|
|

[[next]]
|next
| ?
|
|
|

[[documentation]]
|documentation
|Improvements or corrections over documentation. May also include improvements in documentation generation
|Yes
|
|I guess we can skip this in `asciidoctor.org`

[[github]]
|github
|Related to GitHub native conversion of AsciiDoc in repositories
|No
|
|Only applies to `asciidoctor` (core) project

[[relocated]]
|relocated
|Issue is not in the proper project
|Yes
|Close after _moving_ the issue, current moving = closing & opening a copy (consider using https://github.com/google/github-issue-mover[github-issue-mover])
|

[[improvement]]
|improvement
|see <<enhancement>>
|
|
|Should we keep enhancement and improvement? Since GitHub add both by default I feel like I am missing something, but for me they are the same

[[withdrawn]]
|withdrawn
| ?
|
|
|

[[blocker]]
|blocker
| ?
|
|
|Should we keep this? I don't think it makes much sense given the maturity of the project

[[hackfest]]
|hackfest
|Requires a complex solution
|No
|same as <<bug>>, <<enhancement>>, <<infrastructure>>, <<design>>
|Consider adding `newcomer friendly` as counterpart to this instead of `help wanted`. I like more how it sound (idea taken from the jruby-gradle-plugin).

[[featured]]
|featured
|Specially important new features or corrections
|No
|
|Could be used to highlight this issue in release notes

[[feedback]]
|feedback
| ?
|
| same as <<clarification>>?
|

[[wip]]
|wip (work in progress)
|Solutions requires several tasks. It may aggregate several other issues and many PR's
|No
|
|We may consider breaking it into other issues and avoid big ones

[[unknown]]
|unknown
| ?
|
|
|

[[infrastructure]]
|infrastructure
|Related to infrastructure: CI, building, releasing, etc.
|Yes
|same as <<bug>>, <<enhancement>>, <<hackfest>>, <<design>>
|Not very used, but imo fundamental

[[design]]
|design
|Solution requires a deep analysis of alternatives
|No
|
|same as <<bug>>, <<enhancement>>, <<hackfest>>, <<infrastructure>>

|===

== Other labels

Here are labels not included in `asciidoctor/asciidoctor` but that can be useful to have.

|===
|Name |When to use? |Is fundamental? |Actions |Notes

|invalid
|In case of malfunction reported is confirmed not to be such
|Yes
|
|It is already provided by GitHub

|support
|Questions and doubts related to the use of the tools, syntax, features, etc.
|Yes
|Close after the creator confirms it's solved
|

|===
