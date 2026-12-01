---
id: description
name: Pull request description
mode: error
report: platform
---

Pass when the pull request description follows `.github/pull_request_template.md`
and explains what changed and why. Fail when it is empty, leaves template
sections unanswered, or contradicts the diff.
