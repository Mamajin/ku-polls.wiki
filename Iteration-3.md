### Iteration 3 Plan

**Objective:**  
The primary objective of Iteration 3 is to create a login system that allows user to signup, login and vote as an authenticated user. This increment will ensure that each authenticated user can vote only once per poll question and be able to see their previous vote.

**Milestones:**
1. Implement user authentication and profile management.
2. Improve the poll results page to display more comprehensive statistics.
3. Enhance testing coverage and add code linting.
4. Optimize application performance.

**Features/Work:**
- **User Authentication & Profile Management:**
  - Implement login, logout, and registration functionality.
  - Restrict voting to authenticated users only.
  - Add user profile pages displaying their previous vote.

- **Testing:**
  - Write unit tests for Choice and Vote

- **Installation and Run guide**
  - Added installation guide
  - Added How to run

**Acceptance Criteria:**
1. A navigation bar is present with options for users to “Login”, “Logout”, and "Register".
2. Both unauthenticated and authenticated users can view poll results.
3. A popup prompts unauthenticated users to log in or register when they attempt to vote.
4. Authenticated users can vote once per poll and can see their previously selected choice when revisiting a poll.
6. Authenticated users can change their vote during the active voting period.
