# Pending Review Test

This file tests Gitnotate comment posting when a GitHub PR review is pending.

## Test Steps

1. Open this PR in VSCode with the GitHub Pull Requests extension
2. Start a review from the GH PR extension (don't submit it)
3. Try adding a Gitnotate comment via "Add Comment"
4. The comment should post successfully using the reviews API endpoint


## Additional Content

This paragraph was added to create a reviewable diff.
It contains multiple lines that can be selected for comments.
Gitnotate should be able to post comments even when a GH PR review is pending.
