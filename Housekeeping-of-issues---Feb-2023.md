On the 17th of February 2023 Open5GS project started housekeeping issues created in the Github issue-tracking system

Initially these issues will be triaged. There are several outcomes from Triage:

* Issue is marked for closure (Housekeeping:ToClose)
* Issue is suspected as a bug and will need to be reviewed before closure (Housekeeping:BugToReview)
* Issue is a feature request to review (Housekeeping:FR-toreview)
* Issue should be a discussion (Housekeeping:Discussion)

## Labelling of issues

### Label Housekeeping:Discussion
This label will be applied to issues that may be more appropriate in the context of a discussion. These are potentially feasibility issues, protocol semantic discussions, show-and-tell stories and successes, or feature requests that may require discussion before submission as a well-formed FR. This is not an exhaustive list however

### Label Housekeeping:ToClose
This label will be applied to issues that have not had any significant activity in some time or have clearly been resolved and now require closing. Issues with this label will be closed using bulk closure tooling.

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

