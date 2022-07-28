# The "visit merge" problem

What should AQTS do when you have a FlowTracker2 measurement taken on Wednesday and a CSV of some extra parameter readings taken at that location?

You have two data files and want a single Wednesday visit that contains activities from both files.

At a high level, AQTS should handle the complexity of merging the two bits of data together.

Merging the individual visit activities together is simple in concept, and even simple for many activities, but it gets rather complex with discharge activities, and those measurements are the AQTS bread-and-butter. Implementing discharge-merge wrong, or poorly, or by making up some data is not going to retain our customers' trust, so implementing a solution to this problem has been delayed until we can figure out an adaptable-enough solution that will meet all of customer needs, both for big and small organizations.

As of 2022-July, this problem remains open.

## What should the logic be?

Here is an outline of what the merge logic might be when trying merge existing visit V1 and new visit V2 (on the same day and for the same location), along with any expected difficulties.

### Visit summary - Easy
- Extend the visit start and end times to contain all of V1 and V2.
- Perform a boolean OR of both V1.CompletedActivities and V2.CompletedActivities
- The Party, CollectionAgency fields should be merged with the distinct values from V1 and V2.
- The Weather and Comments fields are multiline. Merge any unique lines of text from V1 and V2.

### Readings, Inspections, and Calibrations - Easy
- These activities are just simple lists, so just combine all the activity lists from V1 and V2 together.

### Cross-Section Surveys and Level Surveys - Easy
- These activities are also simple lists, so just combine all the activity lists from V1 and V2 together.

### Attachments - Easy
- Just combine all the visit attachments together

### Control Condition or Gage Height At Zero Flow - Medium
Both **Control Condition** and **Gage Height at Zero Flow** activities are limited to one-per-visit.

So if V1 has a Control Condition measured but V2 doesn't, then the obvious result should be to use the activity from V1.
Similarly, if only V2 has a Control Condition, then that's what should be retained.

The difficulty arrives when both V1 and V2 have a only-one-per-visit activity.
- Should merge fail if both V1 and V2 have a control condition?
- Should it fail even if all the values in both control conditions are the same? Maybe just silently keeping V1 is fine?
- Should a "first wins" approach be used? Retain an existing control condition from V1 and ignore everything in V2? Or log any ignored V2 values in the comments?

### Discharge activities - Hard

