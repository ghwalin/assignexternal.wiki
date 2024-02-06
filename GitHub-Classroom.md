
# GitHub Classroom as external system
Our school uses GitHub Classroom (see also https://classroom.github.com/videos) as an external system for Python programming assignments. This page shows our setup and workflow.

## 1. User profile in Moodle
Add the GitHub username to the Moodle profile of your students.

## 2. Scripts and workflows for autograding
We use a separate repository for the scripts and workflows that take care of the automatic grading. This avoids duplicating those codes in every repository for each assignment and student.
TODO Link to new autograding repo

## 3. Template repository for the assignment
The template repository contains 
- the starting code for our students
- the definiton of the tests to be run
- a workflow to trigger the autograding in GitHub Classroom. 
TODO add link to new template repository

### 3.1. Test definition
Our scripts for the autograding are controlled by two JSON-files in the folder `.github/classroom`.
#### pygrader.json
This file defines the unit tests to be executed. It contains an array of JSON-objects.

    [
      {
        "name": "Test area base and height",
        "function": "test_area_base_height",
        "timeout": 10,
        "points": 1
      },
      {
        "name": "Test area with three sides",
        "function": "test_area_three_sides",
        "timeout": 10,
        "points": 1
      }
    ]

#### pylint.json
This file defines the options for the Lint.

### 3.2. Workflow classroom.yml
The workflow is in `.github/workflows/classroom.yml`. It runs on every push to the repository or can be run manually.
It first checks if the actor isn't the GitHub Classroom bot and then uses the workflow in the repository with the autograding scripts.

#### classroom.yml
```
name: GitHub Classroom Workflow

on: [push, workflow_dispatch]

permissions:
  checks: write
  issues: write
  actions: read
  contents: read

jobs:
  grading:
    if: ${{ !contains(github.actor, 'classroom') }}
    uses: ghwalin/autograde_python/.github/workflows/grading.yml@main
    with:
      MOODLE: true  # CHANGE true=export grade to moodle
    secrets: inherit

```
#### Secret and Variable
The workflow requires the URL of the moodle webservice. We save this value as a variable `MOODLE_URL` in the repository of the GitHub organization.
To authenticate the request, the workflow also needs the Moodle token you generated for the webservice. This is saved as a secret `MOODLE_TOKEN` in the GitHub organization.

### 4. Create assignments
We first create a new assignment in GitHub Classroom, taking note of the name of the assignment and the link for the students.

Next we create a new "external assignment" in Moodle, copying the name and link of the assignment in GitHub Classroom.

### 5. Auto grading
After the students accept the assignment they solve the assignment and push their code to GitHub. With every push the GitHub workflow runs the tests and calls the Moodle webservice to update the grade for this student.

