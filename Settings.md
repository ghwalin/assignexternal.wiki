# Settings
This page explains the settings for the External Assignment activity.

## General
### Assignment name
This is the name of the assignment in Moodle, e.g. "Python exercise 01".

### External assignment
The name of the assignment in the external system, e.g. "python-ex-01".
The web service will use this name to search for the activity in Moodle.

### Assignment link
The link for your students to the assignment in the external system.

### Always show link
If this option is set, the link will always be displayed on the course page and the page for this activity.
If this option is **not** set, the link will only be displayed when the Allow Submissions From time is reached.

### Description
The description of this assignment.

### Always show description
If this option is set, the description will always be displayed on the course page and the page for this activity.
If this option is **not** set, the description will only show once the *Allow submissions from* time is reached.

## Availability
### Allow submission from
Controls the display of the link and description if "always show link" or "always show description" is disabled.

### Due date
If the external system calls the web service to update a grade after this date, it will be marked as **late**.

### Cut-off date
If the external system calls the web service to update a grade after this date, it will be ignored and the grade/feedback will remain unchanged.

## Grade
The _total grade_ for a student is the sum of the external grade and the manual grade.

### External grade max.
The maximum points for the grade from the external system. If the external system sends a different maximum grade to the webservice, the grade will be scaled to this setting.

#### Example
- The setting for "external grade max." in the Moodle activity is set to 100.
- The external system calls the web service to update a student's grade with
  - grade: 15
  - max: 20

The student's grade in Moodle will be `15/20*100=75`. This avoids conflicts between the grading in the external system and Moodle.

### Manual grade max.
The maximum points for the manual grading.

### Percentage to pass
A student must reach or exceed this percentage of the total grade to pass the assignment. Only useful if the automatic completion is selected.