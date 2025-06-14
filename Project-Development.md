
## Functional Requirements

| ID   | Requirement Name                      | Description                                                                 | Priority  | Status       |
|------|---------------------------------------|-----------------------------------------------------------------------------|-----------|--------------|
| FR01 | User Registration                     | Allows students to create an account with email, password, etc.            | High      | ❌ Not Started |
| FR02 | User Login                            | Allows users to authenticate into the platform.                            | High      | ❌ Not Started |
| FR03 | Rate Professors                       | Students can rate and leave comments about professors.                     | High      | ❌ Not Started |
| FR04 | Rate Courses                          | Students can rate and review past courses.                                 | High      | ❌ Not Started |
| FR05 | Create Semester Plan                  | Users can select courses for the upcoming semester.                        | High      | ❌ Not Started |
| FR06 | Build Weekly Schedule                 | Users can drag and drop courses into a timetable grid.                     | High      | ❌ Not Started |
| FR07 | Share Schedule                        | Users can share their schedules via link or code.                          | Medium    | ❌ Not Started |
| FR08 | Upload Study Materials                | Users can upload notes, PDFs, slides, etc.                                 | Medium    | ❌ Not Started |
| FR09 | Search Materials by Course            | Materials can be filtered and searched by course name or topic.            | Medium    | ❌ Not Started |
| FR10 | Comment on Ratings                    | Users can comment or react to others' reviews and ratings.                 | Low       | ❌ Not Started |
| FR11 | View Professor Statistics             | Show charts and averages for professor ratings.                            | Low       | ❌ Not Started |
| FR12 | Recommendation System                 | Suggests courses or professors based on history or preferences.            | Low       | ❌ Not Started |
| FR13 | View Course or Professor Profile      | Dedicated pages with details, reviews, and ratings.                        | High      | ❌ Not Started |
| FR14 | Report Inappropriate Content          | Users can report comments or materials for moderation.                     | High      | ❌ Not Started |
| FR15 | Follow Courses                        | Users can follow courses to receive updates and new material.              | Low       | ❌ Not Started |
| FR16 | Export Schedule                       | Download schedule as PDF or integrate with Google Calendar.                | Medium    | ❌ Not Started |
| FR17 | Admin Panel                           | Admins can manage users, content, and handle reports.                      | High      | ❌ Not Started |
| FR18 | View Semester History                 | Users can access past semester plans and schedules.                        | Low       | ❌ Not Started |
| FR19 | Advanced Filtering                    | Filter professors/courses by department, semester, difficulty, etc.        | High      | ❌ Not Started |


## User Stories

### FR01 - User Registration
- **User Story**: As a student, I want to register with my email and password so that I can create a personal account.
- **Acceptance Criteria**:
  - A registration form with full name, email, password, confirm password.
  - Validates email format and password strength.
  - Prevents duplicate emails.
  - Redirects to login or dashboard after success.
- **Priority**: High

### FR02 - User Login
- **User Story**: As a student, I want to log in securely so that I can access my personalized dashboard.
- **Acceptance Criteria**:
  - Login form with email and password.
  - Hashes passwords securely.
  - Displays error for invalid credentials.
  - Includes "Remember me" and "Forgot password" features.
- **Priority**: High

### FR03 - Rate Professors
- **User Story**: As a student, I want to rate professors and leave comments so that others can benefit from my feedback.
- **Acceptance Criteria**:
  - Search for and select professors.
  - Rating scale and comment box.
  - Can edit or delete own ratings.
  - Ratings linked to user account.
- **Priority**: High

### FR04 - Rate Courses
- **User Story**: As a student, I want to rate courses I’ve taken so that future students can make informed decisions.
- **Acceptance Criteria**:
  - Rate courses with optional metrics (difficulty, usefulness, workload).
  - Comment section included.
- **Priority**: High

### FR05 - Create Semester Plan
- **User Story**: As a student, I want to select courses for my next semester so that I can plan ahead.
- **Acceptance Criteria**:
  - Browse available courses.
  - Add to semester plan.
  - Prevent duplicates or conflicts.
- **Priority**: High

### FR06 - Build Weekly Schedule
- **User Story**: As a student, I want to drag and drop courses into a weekly schedule so that I can organize my time.
- **Acceptance Criteria**:
  - Grid-based weekly view.
  - Drag and drop interface.
  - Visual warnings for overlaps.
- **Priority**: High

### FR07 - Share Schedule
- **User Story**: As a student, I want to share my semester schedule via a link or code so that I can coordinate with friends.
- **Acceptance Criteria**:
  - Generates public/private shareable URL or code.
  - Read-only view for shared version.
- **Priority**: Medium

### FR08 - Upload Study Materials
- **User Story**: As a student, I want to upload study materials so that others can benefit and I can store resources.
- **Acceptance Criteria**:
  - Supports PDF, DOCX, PPT, images.
  - Link each upload to a course.
  - Visibility options (public/private).
- **Priority**: Medium

### FR09 - Search Materials by Course
- **User Story**: As a student, I want to search for study materials by course so that I can find relevant content easily.
- **Acceptance Criteria**:
  - Search bar and filter system.
  - Results display file type, uploader info.
- **Priority**: Medium

### FR10 - Comment on Ratings
- **User Story**: As a student, I want to comment on others' ratings so that I can discuss and provide further insights.
- **Acceptance Criteria**:
  - Threaded comment system.
  - Like, reply, report options.
- **Priority**: Low

### FR11 - View Professor Statistics
- **User Story**: As a student, I want to view statistics on professors so that I can compare them based on data.
- **Acceptance Criteria**:
  - Show averages and historical rating trends.
  - Filter by year, subject.
  - Include visual graphs.
- **Priority**: Medium

### FR12 - Recommendation System
- **User Story**: As a student, I want the app to recommend professors or courses so that I can explore useful options.
- **Acceptance Criteria**:
  - Recommendations based on user activity or popularity.
  - Shows reason for each suggestion.
- **Priority**: Low

### FR13 - View Course or Professor Profile
- **User Story**: As a student, I want to see detailed profiles of professors and courses so that I can learn more before enrolling.
- **Acceptance Criteria**:
  - Profile includes bio, average ratings, reviews, uploaded materials.
- **Priority**: High

### FR14 - Report Inappropriate Content
- **User Story**: As a student, I want to report inappropriate content so that the platform remains safe and clean.
- **Acceptance Criteria**:
  - “Report” button on comments, reviews, and materials.
  - Sends alert to admin dashboard.
- **Priority**: High

### FR15 - Follow Courses
- **User Story**: As a student, I want to follow courses so that I get updates about new materials or changes.
- **Acceptance Criteria**:
  - Follow/unfollow button.
  - Notification when new content is posted.
- **Priority**: Low

### FR16 - Export Schedule
- **User Story**: As a student, I want to export my schedule so that I can print it or sync it with my calendar.
- **Acceptance Criteria**:
  - Export as PDF or iCal.
  - Sync with Google Calendar.
- **Priority**: Medium

### FR17 - Admin Panel
- **User Story**: As an admin, I want to manage users and content so that I can ensure the community remains moderated.
- **Acceptance Criteria**:
  - Admin dashboard with user/content management.
  - View reports, delete content, block users.
- **Priority**: High

### FR18 - View Semester History
- **User Story**: As a student, I want to view my past semester plans so that I can reflect or reuse my schedules.
- **Acceptance Criteria**:
  - Archived list of past schedules.
  - Option to copy or duplicate to new semester.
- **Priority**: Low

### FR19 - Advanced Filtering
- **User Story**: As a student, I want to filter professors and courses based on attributes so that I can narrow my choices.
- **Acceptance Criteria**:
  - Filter by department, rating, workload, semester.
  - Combine multiple filters for refined results.
- **Priority**: High

