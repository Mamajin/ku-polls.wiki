### Iteration 4 Plan

**Objective:**  
The Objective is to produce a good quality program with clear instructions. 

**Milestones:**
1. Display all published polls, sorted from newest to oldest.
2. Automate testing using GitHub Actions.
3. Review and clean up poll questions and choices.
4. Create data fixtures for Questions, Choices, Votes, and Users.
5. Create data fixtures for Questions, Choices, Votes, and Users.
6. Resolve peer-reviewed issues and prepare a final release.

**Features/Work:**
1. Sort the polls from newest to oldest
2. GitHub Actions will automate unit testing with Python 3.11, using environment variables for testing.
3. The README.md will be updated with installation details, and an installation.md file will guide setup.
4. Data fixtures will be created for polls, votes, and users, and can be loaded individually or together.
5. A release candidate will be tagged and peer-reviewed before final deployment.
6. All issues will be resolved, and the final release (v1.0.0) will be tagged and published.

**Acceptance Criteria:**
1. All published polls are displayed in order of publication date.
2. Sorting is functional and correct from newest to oldest.
3. GitHub Action successfully runs unit tests after every push.
4. Status badge appears in README.md and displays the current status of the tests.
5. README.md includes a description of the app, installation instructions, demo users, and a clear structure.
6. Installation instructions are tested, clear, and complete.
7. The app can be installed with clean polls, users, and votes using the provided fixture files.