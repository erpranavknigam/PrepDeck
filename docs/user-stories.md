# PREP DECK — User Story Backlog

Format follows standard Jira fields (Epic → Story → Acceptance Criteria in Given/When/Then) so each block can be copy-pasted into Jira's create-issue screen, or the table columns can be mapped during a CSV/Excel bulk import (Issue Type, Epic Name, Summary, Description, Acceptance Criteria, Story Points, Priority, Labels).

**Legend**
- `Issue Type: Epic` — top-level grouping, matches a requirements.md section
- `Issue Type: Story` — a single deliverable, written as *As a ⟨role⟩, I want ⟨capability⟩, so that ⟨benefit⟩*
- `AC` — Acceptance Criteria, Given/When/Then
- `SP` — Story Points (Fibonacci: 1, 2, 3, 5, 8)
- Labels use kebab-case so they can be imported as Jira Labels directly

---

## EPIC-01: Authentication & Account Access
**Issue Type:** Epic
**Labels:** `auth`
**Description:** Allow students and admins to register, log in, and recover access to their accounts securely.

### STORY-01.1 — Register
**Issue Type:** Story
**Epic Link:** EPIC-01
**Labels:** `auth`, `student`
**Priority:** Highest
**SP:** 3

**Summary:** As a new student, I want to register with my email and phone number, so that I can create an account on PREP DECK.

**AC:**
- Given I submit a valid registration form, When I have not already registered, Then my account is created with the Student role and I receive a `201 Created` response.
- Given I submit an email or phone number that already exists, When I try to register, Then I receive a `409 Conflict` with a clear error message.
- Given I submit an invalid email format or a weak password, When I try to register, Then I receive a `400 Bad Request` with field-level validation errors.
- Given my password does not meet policy (min 8 chars, upper, lower, digit, special char), Then registration is rejected.

---

### STORY-01.2 — Login
**Issue Type:** Story
**Epic Link:** EPIC-01
**Labels:** `auth`, `student`, `admin`
**Priority:** Highest
**SP:** 3

**Summary:** As a registered user (Student or Admin), I want to log in with my email and password, so that I can access features based on my role.

**AC:**
- Given I enter valid credentials, When I submit the login form, Then I receive an access token and refresh token, and I'm redirected to my role's dashboard.
- Given I enter an incorrect email or password, Then I receive a `401 Unauthorized` with a generic "email or password is incorrect" message (no hint on which field is wrong).
- Given my account is blocked or disabled, When I try to log in, Then I'm shown a clear message explaining my account status.

---

### STORY-01.3 — Forgot Password
**Issue Type:** Story
**Epic Link:** EPIC-01
**Labels:** `auth`, `student`
**Priority:** High
**SP:** 2

**Summary:** As a user who forgot my password, I want to request a reset link by email, so that I can regain access to my account.

**AC:**
- Given I submit a registered email, Then a password reset link is sent and I see a success message.
- Given I submit an unregistered email, Then I still see a generic success message (no account enumeration), while no email is actually sent.

---

### STORY-01.4 — Reset Password
**Issue Type:** Story
**Epic Link:** EPIC-01
**Labels:** `auth`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a user with a valid reset link, I want to set a new password, so that I can log back into my account.

**AC:**
- Given a valid, unexpired reset token, When I submit a new password meeting policy, Then my password is updated and the token is invalidated.
- Given an expired or already-used token, Then I see an error and am prompted to request a new link.
- Given a new password that fails policy, Then I see field-level validation errors.

---

### STORY-01.5 — Logout
**Issue Type:** Story
**Epic Link:** EPIC-01
**Labels:** `auth`
**Priority:** Medium
**SP:** 1

**Summary:** As a logged-in user, I want to log out, so that my session is securely ended on this device.

**AC:**
- Given I click Logout, Then my refresh token is revoked and I'm redirected to the login page.

---

### STORY-01.6 — Refresh Session
**Issue Type:** Story
**Epic Link:** EPIC-01
**Labels:** `auth`, `technical`
**Priority:** High
**SP:** 2

**Summary:** As a logged-in user, I want my session to refresh automatically, so that I'm not logged out unexpectedly while active.

**AC:**
- Given my access token has expired but my refresh token is valid, When the app calls the refresh endpoint, Then I receive a new access token without re-entering my password.
- Given my refresh token is invalid or expired, Then I'm redirected to the login page.

---

## EPIC-02: Navigation Shell
**Issue Type:** Epic
**Labels:** `navigation`, `student`
**Description:** Persistent navigation giving students access to Dashboard, Question Bank, Practice Quiz, My Progress, My Profile, and Logout.

### STORY-02.1 — Global Navigation Menu
**Issue Type:** Story
**Epic Link:** EPIC-02
**Labels:** `navigation`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a student, I want a consistent navigation menu, so that I can move between Dashboard, Question Bank, Practice Quiz, My Progress, My Profile, and Logout from anywhere in the app.

**AC:**
- Given I am logged in, Then the nav menu is visible on every authenticated page.
- Given I click a nav item, Then I'm routed to the correct page and the active item is visually highlighted.
- Given I am on a mobile viewport, Then the nav collapses into a responsive menu (hamburger/bottom-nav).

---

## EPIC-03: Dashboard
**Issue Type:** Epic
**Labels:** `dashboard`, `student`
**Description:** A landing page summarizing the student's stats, progress, and next actions.

### STORY-03.1 — Stat Cards
**Issue Type:** Story
**Epic Link:** EPIC-03
**Labels:** `dashboard`, `student`
**Priority:** High
**SP:** 5

**Summary:** As a student, I want to see key stats (Total Solved, Streak, Mock Interviews Count, Average Score %, Total Quizzes Attempted) on my dashboard, so that I can gauge my progress at a glance.

**AC:**
- Given I open the dashboard, Then all five stat cards load with current values.
- Given the stats are still loading, Then a loading skeleton is shown for each card.
- Given a stat has no data yet (e.g. new user), Then it shows an appropriate zero/empty state rather than an error.

---

### STORY-03.2 — Skill Progress Widget
**Issue Type:** Story
**Epic Link:** EPIC-03
**Labels:** `dashboard`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to see my skill progress by topic on the dashboard, so that I know which areas need more practice.

**AC:**
- Given I open the dashboard, Then I see a visual breakdown of progress per topic/skill.
- Given I have not attempted any questions in a topic, Then that topic shows 0% rather than being omitted silently.

---

### STORY-03.3 — Next Practice Questions
**Issue Type:** Story
**Epic Link:** EPIC-03
**Labels:** `dashboard`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to see 3 recommended practice questions on my dashboard, so that I know what to work on next.

**AC:**
- Given I open the dashboard, Then exactly up to 3 recommended unsolved questions are shown with title and difficulty.
- Given I click a recommended question, Then I'm taken directly to its Question Details page.

---

### STORY-03.4 — Recent Activities
**Issue Type:** Story
**Epic Link:** EPIC-03
**Labels:** `dashboard`, `student`
**Priority:** Medium
**SP:** 2

**Summary:** As a student, I want to see my recent activity feed, so that I can pick up where I left off.

**AC:**
- Given I open the dashboard, Then my most recent submissions, quiz attempts, and bookmarks appear in reverse-chronological order.
- Given I have no activity yet, Then an empty state with a call-to-action ("Solve your first question") is shown.

---

### STORY-03.5 — Today's Challenge
**Issue Type:** Story
**Epic Link:** EPIC-03
**Labels:** `dashboard`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to see today's challenge question on my dashboard, so that I can build a daily practice habit.

**AC:**
- Given I open the dashboard, Then today's challenge question is displayed, based on the current date.
- Given I already completed today's challenge, Then it shows as completed instead of prompting me again.

---

## EPIC-04: Question Bank
**Issue Type:** Epic
**Labels:** `question-bank`, `student`
**Description:** Browse, search, filter, sort, and bookmark coding questions.

### STORY-04.1 — Browse & Filter Question Bank
**Issue Type:** Story
**Epic Link:** EPIC-04
**Labels:** `question-bank`, `student`
**Priority:** Highest
**SP:** 5

**Summary:** As a student, I want to filter and sort the question bank by Category, Company, Difficulty, Topic, Popularity, Newest, Status, Solved, Unsolved, and Bookmarked, so that I can find questions relevant to my prep.

**AC:**
- Given I apply one or more filters, Then only matching questions are shown, paginated.
- Given I choose a sort option, Then results reorder accordingly (e.g. Newest first, Popularity descending).
- Given no questions match my filters, Then an empty state is shown with an option to clear filters.

---

### STORY-04.2 — Search Questions
**Issue Type:** Story
**Epic Link:** EPIC-04
**Labels:** `question-bank`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a student, I want to search questions by keyword/title, so that I can quickly find a specific question.

**AC:**
- Given I type a search term, Then the list updates to matching question titles (debounced, not on every keystroke).
- Given my search returns no results, Then an empty state is shown.

---

### STORY-04.3 — Bookmark a Question
**Issue Type:** Story
**Epic Link:** EPIC-04
**Labels:** `question-bank`, `student`
**Priority:** Medium
**SP:** 2

**Summary:** As a student, I want to bookmark/unbookmark questions from the question bank, so that I can revisit them later.

**AC:**
- Given I click the bookmark icon on a question, Then its bookmark state toggles immediately (optimistic UI) and persists on refresh.
- Given I filter by "Bookmarked", Then only bookmarked questions appear.

---

## EPIC-05: My Progress
**Issue Type:** Epic
**Labels:** `progress`, `student`
**Description:** Detailed analytics on the student's practice history and achievements.

### STORY-05.1 — Progress Overview
**Issue Type:** Story
**Epic Link:** EPIC-05
**Labels:** `progress`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a student, I want to see my overall score, this month's score increase, and total practice hours, so that I can track my improvement over time.

**AC:**
- Given I open My Progress, Then Overall Score, Monthly Score Delta, and Total Practice Hours are displayed accurately.

---

### STORY-05.2 — Weekly Score Trend
**Issue Type:** Story
**Epic Link:** EPIC-05
**Labels:** `progress`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to see a weekly score trend chart, so that I can visualize my progress over recent weeks.

**AC:**
- Given I open My Progress, Then a line/bar chart of weekly scores renders for the last N weeks.
- Given I have fewer than N weeks of history, Then the chart renders only for available weeks without errors.

---

### STORY-05.3 — Practice Activity Heatmap
**Issue Type:** Story
**Epic Link:** EPIC-05
**Labels:** `progress`, `student`
**Priority:** Medium
**SP:** 5

**Summary:** As a student, I want a GitHub-style heatmap of my daily practice activity, so that I can see my consistency at a glance.

**AC:**
- Given I open My Progress, Then a calendar heatmap shows activity intensity per day for the past year.
- Given a day has no activity, Then it's rendered as the lowest intensity color, not omitted.

---

### STORY-05.4 — Topic Mastery
**Issue Type:** Story
**Epic Link:** EPIC-05
**Labels:** `progress`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to see my mastery level per topic, so that I know my strengths and weaknesses.

**AC:**
- Given I open My Progress, Then each topic shows a mastery percentage/level based on my solve rate.

---

### STORY-05.5 — Achievements
**Issue Type:** Story
**Epic Link:** EPIC-05
**Labels:** `progress`, `student`, `gamification`
**Priority:** Low
**SP:** 5

**Summary:** As a student, I want to earn and view achievements (Streaks, Milestones, and others), so that I stay motivated to keep practicing.

**AC:**
- Given I meet an achievement's criteria (e.g. 7-day streak), Then it's automatically unlocked and shown in my achievements list with the date earned.
- Given an achievement is not yet unlocked, Then it appears in a locked/greyed-out state with a hint of how to earn it.

---

## EPIC-06: My Profile & Account Settings
**Issue Type:** Epic
**Labels:** `profile`, `student`
**Description:** Manage personal details, preferences, and account lifecycle.

### STORY-06.1 — Edit Profile Details
**Issue Type:** Story
**Epic Link:** EPIC-06
**Labels:** `profile`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a student, I want to edit my photo, name, college, and company, so that my profile stays up to date.

**AC:**
- Given I update my profile fields and save, Then changes persist and are reflected immediately across the app.
- Given I upload an invalid image (wrong type/too large), Then I see a clear validation error.

---

### STORY-06.2 — Change Password
**Issue Type:** Story
**Epic Link:** EPIC-06
**Labels:** `profile`, `auth`, `student`
**Priority:** High
**SP:** 2

**Summary:** As a student, I want to change my password from my profile, so that I can keep my account secure.

**AC:**
- Given I enter my current password correctly and a valid new password, Then my password is updated.
- Given I enter an incorrect current password, Then I see an error and the password is not changed.

---

### STORY-06.3 — Notification Preferences & Theme
**Issue Type:** Story
**Epic Link:** EPIC-06
**Labels:** `profile`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to configure my notification channels (Email/Mobile/WhatsApp), frequency, preferred language, and light/dark theme, so that the app matches my preferences.

**AC:**
- Given I toggle a notification channel or change frequency, Then the setting is saved and applied going forward.
- Given I switch the theme, Then the UI updates immediately and persists on next login.

---

### STORY-06.4 — Disable Account
**Issue Type:** Story
**Epic Link:** EPIC-06
**Labels:** `profile`, `student`
**Priority:** Medium
**SP:** 2

**Summary:** As a student, I want to temporarily disable my account, so that I can stop using the platform without permanently losing my data.

**AC:**
- Given I confirm the disable action, Then I'm logged out and cannot log in again until an admin or self-service re-enables the account.

---

### STORY-06.5 — Delete Account
**Issue Type:** Story
**Epic Link:** EPIC-06
**Labels:** `profile`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to permanently delete my account, so that my data is removed if I no longer want to use PREP DECK.

**AC:**
- Given I confirm deletion (with a re-authentication or typed confirmation step), Then my account is soft-deleted and I'm logged out immediately.
- Given I try to log in after deletion, Then I receive a clear "account not found/deleted" message.

---

## EPIC-07: Question Details & Solving Experience
**Issue Type:** Epic
**Labels:** `question-details`, `student`
**Description:** The core problem-solving screen: read a question, write code, get hints, submit, and discuss.

### STORY-07.1 — View Question Details
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`
**Priority:** Highest
**SP:** 5

**Summary:** As a student, I want to view a question's description, input/output format, constraints, and sample input/output, so that I understand what I need to solve.

**AC:**
- Given I open a question, Then description, input format, output format, constraints, and at least one sample input/output are displayed.
- Given the question fails to load, Then an error state with a retry option is shown.

---

### STORY-07.2 — Navigate Between Questions
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`
**Priority:** Medium
**SP:** 2

**Summary:** As a student, I want Previous/Next buttons on the question detail page, so that I can move through the question set without going back to the list.

**AC:**
- Given I click Next/Previous, Then I'm taken to the adjacent question in my current filtered/sorted list context.
- Given I'm on the first/last question, Then Previous/Next is disabled accordingly.

---

### STORY-07.3 — Show Hint
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`
**Priority:** Medium
**SP:** 2

**Summary:** As a student, I want to reveal hints for a question, so that I can get help without seeing the full solution.

**AC:**
- Given I click "Show Hint", Then the next hint in sequence is revealed.
- Given no more hints are available, Then the button is disabled/hidden.

---

### STORY-07.4 — Bookmark from Question Details
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`
**Priority:** Low
**SP:** 1

**Summary:** As a student, I want to bookmark a question from its detail page, so that I don't have to go back to the question bank.

**AC:**
- Given I toggle the bookmark icon, Then the state updates and persists, matching the question bank view.

---

### STORY-07.5 — View Editorial / Explanation
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`
**Priority:** Medium
**SP:** 2

**Summary:** As a student, I want to read the editorial/explanation for a question, so that I can learn the intended approach.

**AC:**
- Given I open the editorial tab, Then the explanation content is displayed.
- Given no editorial exists for a question yet, Then an appropriate empty state is shown instead of a blank tab.

---

### STORY-07.6 — View Related Questions
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`
**Priority:** Low
**SP:** 2

**Summary:** As a student, I want to see related questions, so that I can continue practicing similar problems.

**AC:**
- Given I open a question, Then a list of related questions (title, difficulty, topic) is shown with links to each.

---

### STORY-07.7 — Discuss a Question
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`, `community`
**Priority:** Medium
**SP:** 5

**Summary:** As a student, I want to view and post discussion comments (including replies) on a question, so that I can learn from and help other students.

**AC:**
- Given I open the Discuss tab, Then a paginated, sorted (newest/oldest) list of comments is shown.
- Given I post a comment, Then it appears in the list immediately and is persisted.
- Given I reply to a comment, Then it's nested under the parent comment.

---

### STORY-07.8 — Submit a Solution
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`, `core`
**Priority:** Highest
**SP:** 8

**Summary:** As a student, I want to submit my code for a question, so that it's evaluated against test cases and my result is recorded.

**AC:**
- Given I submit valid code, Then it's executed against all test cases and I see pass/fail, execution time, and test cases passed/total.
- Given my code fails to compile/run, Then I see a clear error output rather than a generic failure.
- Given my submission passes, Then the question is marked Solved in the question bank and my stats update.

---

### STORY-07.9 — Auto Draft Save
**Issue Type:** Story
**Epic Link:** EPIC-07
**Labels:** `question-details`, `student`, `nfr`
**Priority:** High
**SP:** 5

**Summary:** As a student, I want my in-progress code to be auto-saved as a draft, so that I never lose my work if I close the tab or navigate away before submitting.

**AC:**
- Given I'm actively editing code, Then it's periodically auto-saved as a draft without requiring manual save.
- Given I reopen a question I was previously working on, Then my last saved draft (or last submission, if no draft exists) is pre-loaded into the editor.
- Given the auto-save request fails (e.g. network issue), Then it retries silently without interrupting my typing.

---

## EPIC-08: Practice Quiz Module
**Issue Type:** Epic
**Labels:** `quiz`, `student`
**Description:** Timed, multiple-choice quiz experience with pause/resume support.

### STORY-08.1 — Configure & Start a Quiz
**Issue Type:** Story
**Epic Link:** EPIC-08
**Labels:** `quiz`, `student`
**Priority:** High
**SP:** 5

**Summary:** As a student, I want to choose a topic, difficulty, and number of questions before starting a quiz, so that I can practice exactly what I need.

**AC:**
- Given I select valid quiz parameters and click Start, Then a new quiz attempt is created and the first question is shown with a running timer.
- Given I select parameters with no matching questions available, Then I see an error before the quiz starts.

---

### STORY-08.2 — Answer Quiz Questions
**Issue Type:** Story
**Epic Link:** EPIC-08
**Labels:** `quiz`, `student`
**Priority:** High
**SP:** 5

**Summary:** As a student, I want to select an option and move Next/Previous through quiz questions, so that I can complete the quiz at my own pace within the time limit.

**AC:**
- Given I select an option, Then my answer is saved and I can navigate to the next/previous question without losing it.
- Given I revisit a previously answered question, Then my selected option is still shown as selected.
- Given the timer runs out, Then the quiz auto-submits with whatever answers were saved.

---

### STORY-08.3 — Pause & Resume Quiz
**Issue Type:** Story
**Epic Link:** EPIC-08
**Labels:** `quiz`, `student`
**Priority:** Medium
**SP:** 5

**Summary:** As a student, I want to pause and resume a quiz, so that I can step away without losing progress or being penalized unfairly on time.

**AC:**
- Given I click Pause, Then the timer stops and my current state is saved.
- Given I click Resume, Then the quiz continues from where I left off with the timer restarting from the paused value.

---

### STORY-08.4 — Submit Quiz
**Issue Type:** Story
**Epic Link:** EPIC-08
**Labels:** `quiz`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a student, I want to submit my quiz, so that it's scored and I can see my result.

**AC:**
- Given I click Submit (or the timer expires), Then all my saved answers are evaluated and I'm taken to the Result page.
- Given I try to submit an already-submitted attempt, Then I receive an appropriate error rather than a duplicate score.

---

## EPIC-09: Quiz Result Page
**Issue Type:** Epic
**Labels:** `quiz`, `student`
**Description:** Post-quiz scoring and review.

### STORY-09.1 — View Quiz Result Summary
**Issue Type:** Story
**Epic Link:** EPIC-09
**Labels:** `quiz`, `student`
**Priority:** High
**SP:** 3

**Summary:** As a student, I want to see my score, correct/incorrect/skipped counts, percentage, and time taken after a quiz, so that I understand how I performed.

**AC:**
- Given my quiz is submitted, Then the result page shows Score, Correct, Incorrect, Skipped, Percentage, and Time Taken accurately.

---

### STORY-09.2 — Topic-Wise Performance
**Issue Type:** Story
**Epic Link:** EPIC-09
**Labels:** `quiz`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to see my performance broken down by topic, so that I know which topics to revisit.

**AC:**
- Given I view my result, Then a topic-wise breakdown of correct vs. total is shown.

---

### STORY-09.3 — Review Answers
**Issue Type:** Story
**Epic Link:** EPIC-09
**Labels:** `quiz`, `student`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want to review each question with my selected answer and the correct answer, so that I can learn from my mistakes.

**AC:**
- Given I click "Review Answers", Then each question shows my selected option, the correct option, and whether I was right or wrong.

---

## EPIC-10: Admin — User Management
**Issue Type:** Epic
**Labels:** `admin`, `user-management`
**Description:** Allow admins to log in and manage student accounts.

### STORY-10.1 — Admin Login
**Issue Type:** Story
**Epic Link:** EPIC-10
**Labels:** `admin`, `auth`
**Priority:** Highest
**SP:** 2

**Summary:** As an admin, I want to log in with elevated privileges, so that I can access the admin console.

**AC:**
- Given I log in with an account that has the Admin role, Then I'm routed to the Admin Dashboard instead of the Student Dashboard.
- Given a Student account tries to access admin routes directly, Then access is denied with a `403 Forbidden`.

---

### STORY-10.2 — List & Search Users
**Issue Type:** Story
**Epic Link:** EPIC-10
**Labels:** `admin`, `user-management`
**Priority:** High
**SP:** 3

**Summary:** As an admin, I want to view and search all registered users, so that I can find the account I need to act on.

**AC:**
- Given I open the users list, Then it's paginated and searchable by name/email.

---

### STORY-10.3 — Block / Unblock a User
**Issue Type:** Story
**Epic Link:** EPIC-10
**Labels:** `admin`, `user-management`
**Priority:** High
**SP:** 3

**Summary:** As an admin, I want to block or unblock a user, so that I can prevent abusive accounts from accessing the platform.

**AC:**
- Given I block a user with a reason, Then they can no longer log in and see a message referencing the block.
- Given I unblock a user, Then their access is restored immediately.

---

### STORY-10.4 — Disable / Enable a User
**Issue Type:** Story
**Epic Link:** EPIC-10
**Labels:** `admin`, `user-management`
**Priority:** Medium
**SP:** 2

**Summary:** As an admin, I want to disable or re-enable a user account, so that I can manage account lifecycle separately from blocking for abuse.

**AC:**
- Given I disable a user, Then they cannot log in until an admin re-enables the account.

---

### STORY-10.5 — View User Reports
**Issue Type:** Story
**Epic Link:** EPIC-10
**Labels:** `admin`, `reports`
**Priority:** Medium
**SP:** 5

**Summary:** As an admin, I want to view a report of user activity and performance, filterable by date range, so that I can monitor platform engagement.

**AC:**
- Given I open the reports page, Then I see per-user totals (solved, quizzes attempted, average score) and last-active date.
- Given I filter by a date range, Then the report recalculates for that range.

---

## EPIC-11: Admin — Content Management
**Issue Type:** Epic
**Labels:** `admin`, `content`
**Description:** CRUD operations for questions, quizzes, and their taxonomy (topics, tags, companies).

### STORY-11.1 — Admin Dashboard Stats
**Issue Type:** Story
**Epic Link:** EPIC-11
**Labels:** `admin`, `dashboard`
**Priority:** High
**SP:** 5

**Summary:** As an admin, I want to see platform-wide stats (questions by topic/difficulty, total users, total questions solved, total quizzes, quizzes solved), so that I have visibility into overall platform health.

**AC:**
- Given I open the admin dashboard, Then all listed stats load and reflect current data.

---

### STORY-11.2 — Create / Edit / Delete Questions
**Issue Type:** Story
**Epic Link:** EPIC-11
**Labels:** `admin`, `content`, `questions`
**Priority:** Highest
**SP:** 8

**Summary:** As an admin, I want to create, edit, and delete coding questions (with description, formats, constraints, samples, difficulty, hints, topics, tags, and companies), so that the question bank stays accurate and current.

**AC:**
- Given I fill out all required question fields and save, Then a new question is created and immediately visible to students.
- Given I edit an existing question, Then changes are saved and reflected without breaking existing submission history.
- Given I delete a question, Then it's removed (or archived) and no longer appears in the student-facing question bank.
- Given I omit a required field, Then I see field-level validation errors and the save is blocked.

---

### STORY-11.3 — Create / Edit / Delete Quizzes
**Issue Type:** Story
**Epic Link:** EPIC-11
**Labels:** `admin`, `content`, `quiz`
**Priority:** High
**SP:** 8

**Summary:** As an admin, I want to create, edit, and delete quizzes (with name, description, duration, question set, and schedule), so that I can curate practice quizzes for students.

**AC:**
- Given I create a quiz with a unique name, duration, and set of questions, Then it becomes available to students within its start/end window.
- Given I edit a quiz that has active attempts in progress, Then in-progress attempts are unaffected by the edit.
- Given I delete a quiz, Then it's no longer offered to students, while historical attempts remain intact for reporting.

---

### STORY-11.4 — Manage Topics, Tags & Companies
**Issue Type:** Story
**Epic Link:** EPIC-11
**Labels:** `admin`, `content`, `taxonomy`
**Priority:** Medium
**SP:** 5

**Summary:** As an admin, I want full CRUD over Topics, Tags, and Companies, so that I can maintain a clean, consistent taxonomy for categorizing questions.

**AC:**
- Given I create a topic/tag/company with a unique name, Then it becomes available for tagging questions.
- Given I try to create a duplicate name, Then I receive a `409 Conflict`.
- Given I delete a topic/tag/company that's in use, Then I'm warned about the impact before confirming (or the deletion is blocked, per business rule).

---

## EPIC-12: Non-Functional Requirements
**Issue Type:** Epic
**Labels:** `nfr`, `technical`
**Description:** Cross-cutting quality attributes that apply across all features rather than a single screen.

### STORY-12.1 — Responsive Layouts
**Issue Type:** Story
**Epic Link:** EPIC-12
**Labels:** `nfr`, `responsive`
**Priority:** High
**SP:** 5

**Summary:** As a student, I want the app to work well on mobile, tablet, and desktop, so that I can practice from any device.

**AC:**
- Given I load any core page at mobile, tablet, and desktop breakpoints, Then layout, navigation, and interactive elements remain usable without horizontal scrolling or overlap.

---

### STORY-12.2 — Loading, Empty & Error States
**Issue Type:** Story
**Epic Link:** EPIC-12
**Labels:** `nfr`, `ui-states`
**Priority:** High
**SP:** 5

**Summary:** As a student, I want clear loading, empty, and error states across the app, so that I always understand what's happening even when data is slow, missing, or fails to load.

**AC:**
- Given a page/component is fetching data, Then a loading skeleton or spinner is shown (not a blank screen).
- Given a list/page has no data, Then a designed empty state with helpful next-step messaging is shown.
- Given a request fails, Then an error state with a retry action is shown instead of a silent failure or raw error.

---

### STORY-12.3 — Authentication & Authorization Guardrails
**Issue Type:** Story
**Epic Link:** EPIC-12
**Labels:** `nfr`, `security`, `auth`
**Priority:** Highest
**SP:** 5

**Summary:** As a platform owner, I want all endpoints and routes protected according to role (Student/Admin), so that users can only access data and actions they're authorized for.

**AC:**
- Given an unauthenticated request hits a protected endpoint, Then it receives a `401 Unauthorized`.
- Given a Student attempts an Admin-only action, Then it receives a `403 Forbidden`.
- Given passwords are stored, Then they are hashed, never stored or logged in plaintext.

---

### STORY-12.4 — Performance & Scalability
**Issue Type:** Story
**Epic Link:** EPIC-12
**Labels:** `nfr`, `performance`, `scalability`
**Priority:** High
**SP:** 8

**Summary:** As a platform owner, I want the system to stay fast and handle many concurrent users, so that the platform remains usable as it grows.

**AC:**
- Given normal expected load, Then key pages (Dashboard, Question Bank, Question Details) load within an agreed performance budget (e.g. < 2s TTI).
- Given concurrent users submit code or take quizzes simultaneously, Then the system remains responsive without data corruption or lost submissions.

---

### STORY-12.5 — Cross-Browser Compatibility
**Issue Type:** Story
**Epic Link:** EPIC-12
**Labels:** `nfr`, `cross-browser`
**Priority:** Medium
**SP:** 3

**Summary:** As a student, I want the app to work consistently across major browsers, so that my experience isn't degraded by my choice of browser.

**AC:**
- Given I use the latest versions of Chrome, Firefox, Safari, and Edge, Then core flows (auth, question solving, quiz taking) function identically without visual breakage.

---

# Jira CSV Import Reference

If bulk-importing via Jira's CSV importer, map columns as follows:

| CSV Column         | Source in this document      |
| ------------------- | ----------------------------- |
| Issue Type          | `Issue Type` field             |
| Summary             | Bold **Summary** line (the "As a... I want... so that..." sentence) |
| Description         | Acceptance Criteria (AC) block, plus Epic Link context |
| Epic Name / Epic Link | Epic heading (e.g. `EPIC-04`) / `Epic Link` field |
| Story Points          | `SP` field |
| Priority              | `Priority` field |
| Labels                | `Labels` field |