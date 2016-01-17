# The Problem

We may want to support review "phases", where a reviewer submits more than one review. Review phases complicate the HotCRP permissions system, whereby we can obtain all information pertaining to whether a user can read a paper by left-joining with one or more at-most-once tables, such as `PaperConflict` and `PaperReview`.

# `reviewNeedsSubmit` is too weird

`reviewNeedsSubmit` takes one of three values.

* `0`: The review is submitted, or submission is not required.
* `1`: The review is unsubmitted, and submission is expected.
* `-1`: This review is a secondary review, and its author has delegated to an external or PC review, but that delegated review is not completed.

`reviewNeedsSubmit` is used for two purposes.

1. Counting whether a review has been “started.” This information is shown to users. A review is “started” if `reviewNeedsSubmit>=0`
2. Counting whether a review is expected. This information is shown to reviewers. (“Reviews are overdue.”)
3. To distinguish 