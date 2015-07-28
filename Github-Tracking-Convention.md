#Git

## Committing

Always include the issue number along with the commit message:
>Implement FooBar #23

## Pull Requesting

Always include the issue number in the comments section:
>Implements #29

# Issues

Issues will be centrally managed from the Hatfield.EnviroData.Core project.
 --  Please add 3 tags to each issue, representing issue type, module, and sprint (milestone)

Only child issues should reference their parents (and not the other way around). The only exception is when manually [closing issues](#closing-issues).

## Creating New Parent Issues

Every parent issue should be labelled with "requirement".

## Creating New Child Issues

Every child issue should have a parent and should be labelled with "feature".

Format new issues as follows.

>Parent: #ParentIssueNumber

>Deadline: January 1, 2015 (Optional)

## Closing Issues

Close issues in one of two ways:

1. Use the "closes", "fixes", "resolved" keywords on your commit message (See https://help.github.com/articles/closing-issues-via-commit-messages/):
>Implement FooBar
>Closes #23

2. Manually close the issue while providing a useful comment along with the SHA of the relevant commit(s):
>Implement FooBar class and unit tests SHA1234

Important: Reference the relevant child issue (not the parent) to avoid flooding the parent thread.