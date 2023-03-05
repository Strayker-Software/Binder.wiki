## Pull Requests Creation

Target `develop` for your feature and hotfix branches PRs, `main` for release branches.

Fill all data of PR's description, based on PR template: Summary - what is happening in this PR, Details - describe changes more briefly.

If your PR is changeing something visual (eg. component on frontend) add screenshot to Summary in description.
This technic is helping the reviewer check, if visual changes are working after compilation.

Fill up the following PR's metadata:
- Reviewer: @StraykerPL,
- Assignee: yourself,
- Labels: issue template will add them,
- Development: connect your ticket here,

## Code Review

When you were assigned as a reviewer of some PR, you need to check correctness of changes.

Here is a checklist to follow when performing review:
- Check if PR is requesting merge to correct branch,
- Check PR's metadata are filled,
- Check PR's description to follow guidelines,
- Check if every CI action is passing,
- Check changes to follow guidelines,

This project is following this guidelines:
- use design patterns where useful,
- use simple instructions, focus on code readability,
- prevent code integrity, if something is already done in one way, stick to it or change everything to another way,
- take under consideration computational complexity and general optimisation, prevent adding not used vars, overworking loops etc.
- watch for coding standards following,