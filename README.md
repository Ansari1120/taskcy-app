# Taskcy

Taskcy helps small teams plan work, hand it out and follow it until it is done. Admins create projects and teams and assign tasks; members update and discuss them in one place.

**[Download the latest APK](https://github.com/Ansari1120/taskcy-app/releases/latest/download/Taskcy.apk)** (Android)

## Features

- **Onboarding:** Four short screens introduce the app.
- **Sign in:** Email and password, a one-time code, Google, or guest access. New accounts wait for an admin to approve them, and password reset is verified by a code.
- **Admin dashboard:** Progress at a glance, and a + menu to create a task, project, team or label.
- **Approvals:** Admins accept or reject new signups.
- **Tasks:** Due date, priority, status and optional expiry. Members swipe to move a task forward, comment and attach images. Admins create and edit tasks.
- **Projects:** Progress, people and tasks for each project.
- **Teams:** Group people once and assign work to all of them. Since 1.4.0 each team has a description, a lead and its own page with progress, overdue work and every member's workload.
- **Labels:** One shared list to sort, find and report on work. A label can alert the team.
- **Notifications:** In-app and push updates, urgent ones first.
- **Reports and statistics:** Tap any number to see the tasks behind it.
- **Profile:** Edit profile, change password, light and dark themes.
- **Guest mode:** Try the app with sample data that resets every day. No account needed.

## Built with

React Native (TypeScript), Zod, Node.js, Express, MongoDB and Firebase.

## Install

1. Download `Taskcy.apk` on your Android phone.
2. Open it. If Android asks, allow your browser or file manager to install unknown apps.
3. Tap **Continue as guest** to look around, or create an account (an admin approves new accounts).

If you have an older Taskcy build installed, this one installs as a separate app. Remove the old one.

## Screenshots

### Onboarding

<img src="screenshots/onboarding/01-welcome.png" width="200" alt="Welcome" title="Welcome"> <img src="screenshots/onboarding/02-create-a-space.png" width="200" alt="Create a space" title="Create a space"> <img src="screenshots/onboarding/03-work-structured.png" width="200" alt="Work structured" title="Work structured"> <img src="screenshots/onboarding/04-manage-tasks.png" width="200" alt="Manage tasks" title="Manage tasks">

### Sign in

<img src="screenshots/auth/01-login.png" width="200" alt="Login" title="Login"> <img src="screenshots/auth/02-login-options.png" width="200" alt="Login options" title="Login options"> <img src="screenshots/auth/03-admin-login.png" width="200" alt="Admin login" title="Admin login"> <img src="screenshots/auth/04-create-account.png" width="200" alt="Create account" title="Create account"> <img src="screenshots/auth/05-forgot-password.png" width="200" alt="Forgot password" title="Forgot password"> <img src="screenshots/auth/06-code-login-email.png" width="200" alt="Code login email" title="Code login email">

### Admin dashboard

<img src="screenshots/admin-dashboard/01-dashboard-overview.png" width="200" alt="Dashboard overview" title="Dashboard overview"> <img src="screenshots/admin-dashboard/02-dashboard-tiles.png" width="200" alt="Dashboard tiles" title="Dashboard tiles"> <img src="screenshots/admin-dashboard/04-create-menu.png" width="200" alt="Create menu" title="Create menu">

### Approvals

<img src="screenshots/approvals/01-new-signups.png" width="200" alt="New signups" title="New signups">

### Tasks

<img src="screenshots/tasks/02-user-task-list.png" width="200" alt="User task list" title="User task list"> <img src="screenshots/tasks/03-admin-task-detail.png" width="200" alt="Admin task detail" title="Admin task detail"> <img src="screenshots/tasks/04-task-detail-priority-expiry.png" width="200" alt="Task detail priority expiry" title="Task detail priority expiry"> <img src="screenshots/tasks/05-task-detail-labels-team.png" width="200" alt="Task detail labels team" title="Task detail labels team"> <img src="screenshots/tasks/06-edit-task-form.png" width="200" alt="Edit task form" title="Edit task form"> <img src="screenshots/tasks/07-new-task-form.png" width="200" alt="New task form" title="New task form"> <img src="screenshots/tasks/08-new-task-form-options.png" width="200" alt="New task form options" title="New task form options"> <img src="screenshots/tasks/09-user-task-detail.png" width="200" alt="User task detail" title="User task detail"> <img src="screenshots/tasks/10-user-task-labels-team.png" width="200" alt="User task labels team" title="User task labels team">

### Projects

<img src="screenshots/projects/02-user-project-list.png" width="200" alt="User project list" title="User project list"> <img src="screenshots/projects/06-new-project-form.png" width="200" alt="New project form" title="New project form"> <img src="screenshots/projects/07-user-project-detail.png" width="200" alt="User project detail" title="User project detail">

### Teams

<img src="screenshots/teams/01-admin-teams.png" width="200" alt="Teams (admin)" title="Teams (admin)"> <img src="screenshots/teams/04-admin-team-detail.png" width="200" alt="Team detail (admin)" title="Team detail (admin)"> <img src="screenshots/teams/06-edit-team-form.png" width="200" alt="Edit team and lead" title="Edit team and lead"> <img src="screenshots/teams/02-new-team-form.png" width="200" alt="New team" title="New team"> <img src="screenshots/teams/03-user-teams.png" width="200" alt="Teams (member)" title="Teams (member)"> <img src="screenshots/teams/05-member-team-detail.png" width="200" alt="Team detail (member)" title="Team detail (member)">

### Labels

<img src="screenshots/labels/03-new-label-form.png" width="200" alt="New label form" title="New label form">

### Notifications

<img src="screenshots/notifications/01-admin-activity.png" width="200" alt="Admin activity" title="Admin activity"> <img src="screenshots/notifications/03-user-notifications-list.png" width="200" alt="User notifications list" title="User notifications list">

### Reports and statistics

<img src="screenshots/reports-statistics/01-admin-reports.png" width="200" alt="Admin reports" title="Admin reports"> <img src="screenshots/reports-statistics/04-user-statistics.png" width="200" alt="User statistics" title="User statistics"> <img src="screenshots/reports-statistics/05-user-statistics-breakdown.png" width="200" alt="User statistics breakdown" title="User statistics breakdown">

### Profile

<img src="screenshots/profile/01-admin-profile.png" width="200" alt="Admin profile" title="Admin profile"> <img src="screenshots/profile/02-admin-profile-support.png" width="200" alt="Admin profile support" title="Admin profile support"> <img src="screenshots/profile/03-edit-profile.png" width="200" alt="Edit profile" title="Edit profile"> <img src="screenshots/profile/04-change-password.png" width="200" alt="Change password" title="Change password"> <img src="screenshots/profile/05-user-profile.png" width="200" alt="User profile" title="User profile"> <img src="screenshots/profile/06-user-profile-settings.png" width="200" alt="User profile settings" title="User profile settings"> <img src="screenshots/profile/07-dark-mode-tasks.png" width="200" alt="Dark mode tasks" title="Dark mode tasks">

### Help and about

<img src="screenshots/help-about/01-help.png" width="200" alt="Help" title="Help"> <img src="screenshots/help-about/02-about.png" width="200" alt="About" title="About"> <img src="screenshots/help-about/03-about-features.png" width="200" alt="About features" title="About features">

### Guest mode

<img src="screenshots/guest-mode/01-guest-tasks.png" width="200" alt="Guest tasks" title="Guest tasks"> <img src="screenshots/guest-mode/02-guest-projects.png" width="200" alt="Guest projects" title="Guest projects"> <img src="screenshots/guest-mode/03-guest-teams.png" width="200" alt="Guest teams" title="Guest teams"> <img src="screenshots/guest-mode/04-guest-profile.png" width="200" alt="Guest profile" title="Guest profile"> <img src="screenshots/guest-mode/05-guest-profile-limits.png" width="200" alt="Guest profile limits" title="Guest profile limits"> <img src="screenshots/guest-mode/06-guest-notifications.png" width="200" alt="Guest notifications" title="Guest notifications">

This repository holds downloads and screenshots only.
