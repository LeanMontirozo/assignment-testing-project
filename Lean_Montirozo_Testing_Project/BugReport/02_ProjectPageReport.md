
## Summary (Summarize the bug encountered concisely)

The Project creation allows submission without the entering a project name or does not clearly display a validation error.

## Steps to reproduce     

-Go to the link https://gitlab.com/projects/new
-Leave the Project name empty
-Click on “Create project”

## What is the current bug behavior?

The system allows the user to click the Create project button without entering the project name and have no clear or visible validation error message is displayed.

## What is the expected correct behavior?

The system should prevent project creation and show a clear validation error message indicate that the project name is required.

     
## Relevant logs and/or screenshots

-There is No logs available.


## Possible fixes

-Add frontend validation to ensure the project name field is not empty
-Show  a very clear error message when the field is empty
-Disable the Create project button until required fields are filled

## Whom do you report/ Assign To/ Tags

-Assigned to: Frontend Developer / GitLab UI Team
-Tags: bug, validation, UI, project-creation

## Priority

Very High because it affects core functionality the project creation.
