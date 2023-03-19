On the 17th of February 2023 Open5GS project started housekeeping issues created in the Github issue-tracking system

Initially these issues will be triaged. There are several outcomes from Triage:

* Issue is marked for closure (Housekeeping:ToClose)
* Issue is suspected as a bug and will need to be reviewed before closure (Housekeeping:BugToReview)
* Issue is a feature request to review (Housekeeping:FR-toreview)
* Issue should be a discussion (Housekeeping:Discussion)

The goal of this exercise is to re-establish the issues area of Github as the project task tracking and management functions for the project. At present Open5GS issues section on Github is the go-to place for technical support and issues unrelated to to project management. Support and discussions should be undertaken in the projects [discussions area](https://github.com/open5gs/open5gs/discussions)

## Labelling of issues

### Label Housekeeping:Discussion
This label will be applied to issues that may be more appropriate in the context of a discussion. These are potentially feasibility issues, protocol semantic discussions, show-and-tell stories and successes, or feature requests that may require discussion before submission as a well-formed FR. This is not an exhaustive list however

### Label Housekeeping:ToClose
This label will be applied to issues that have not had any significant activity in some time or have clearly been resolved and now require closing. Issues with this label will be closed using bulk closure tooling. Additionally, any issues which are clearly not bugs, or feature requests

### Label Housekeeping:BugToReview
If a bug is suspected, and there's no firm conclusion in the history of the case, then this label will be applied. Bugs under this label will require review before closure.

### Label Housekeeping:FR-toreview
Where an issue looks like it may be a useful feature, this label will be applied. Issues with this label will require further review and possible requests for refinement before being formally submitted and added to a project/milestone.

## Direct issue closure
An issue will be directly closed if:
1. The issue does not relate to Open5GS (A number of Kamailio/IMS questions)
2. The issue is not well-formed or understandable.

## Follow-up actions
1. Close issues flagged for closure
2. Setup github actions to flag and manage stale issues


## Proposed Github action for stale issues:

```
name: Mark stale issues and pull requests

on:
  schedule:
  - cron: '55 12 * * *'

jobs:
  stale:

    runs-on: ubuntu-latest
    permissions:
      issues: write
      pull-requests: write

    steps:
    - uses: actions/stale@v5
      with:
        # DEBUG Only at first...
        debug-only: true
        operations-per-run: 50
        enable-statistics: true
        remove-stale-when-updated: true
        exempt-issue-labels: 'status:accepted,status:blocked,status:more-info-needed,status:milestone-required,Help Wanted'
        exempt-all-milestones: true
        stale-issue-label: 'Housekeeping:ToClose'
        
        days-before-stale: 60
        stale-issue-message: >
          This issue has been marked as stale because there has been no recent activity on it. If there is
          no further activity, it will be closed. The Open5GS team is a small but dedicated team with limited 
          resources and may not be able to address every issue directly. **Do not** attempt to circumvent this 
          by 'bumping' the issue; doing so will result in it's immediate closure and possibly your exclusion 
          from participating in any future discussions.      
        stale-pr-message: >
          As there has been no recent activity on this PR, it has been marked as stale. It will be automatically
          closed if no further action is taken.
        
        
        days-before-close: 30
        days-before-pr-close: -1
        close-issue-message: >
          This issue has been closed automatically due to lack of activity. This has been done to try
          and reduce the amount of noise. Please do not comment any further. The Open5GS Team may choose to
          re-open this issue if necessary.
        close-pr-message: >
          This PR has been closed due to an absence of activity. 
```

