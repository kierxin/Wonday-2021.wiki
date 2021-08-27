# Backend Routes

## HTML

- `GET /StaticPagesController#Root`

## API Endpoints

#### SESSION

-   `POST  /api/session`  login

-   `DELETE /api/session`  logout

#### USERS

-   `GET  /api/users/:id`  if @user == current_user, shows user's most recently viewed project

-   `GET  /api/tasks/:task_id/users`  return list of users assigned to a specific task

-   `GET  /api/teams/:team_id/users`  return list of users on a particular team

-   `GET  /api/projects/project_id/users`  return list of users working on a specific project

-   `POST  /api/users`  sign up a new user; if referred via email, redirect to project; else, direct to make new project

-   `PATCH  /api/users/id`  edit a user (only if @user == current_user)

#### TASKS

-   `GET  /api/users/:user_id/tasks`  users may filter tasks by user assigned to do them

-   `GET  /api/projects/:project_id/tasks`  view all of a project's tasks

-   `POST  /api/lists/:list_id/tasks/:id`  users may create tasks, which are grouped in lists

-   `PATCH  /api/lists/:list_id/tasks/:id`  users may modify tasks, which are grouped in lists

-   `DELETE  /api/lists/:list_id/tasks/:id`  users may delete tasks, which are grouped in lists

#### COLUMNS

-   `GET  /api/tasks/task_id/columns`  view all of a task's columns

-   `POST  /api/tasks/task_id/columns/:id`  users may create columns, which belong to tasks

-   `PATCH  /api/tasks/task_id/columns/:id`  users may modify columns, which belong to tasks

-   `DELETE  /api/tasks/task_id/columns/:id`  users may delete columns, which belong to tasks

#### LISTS

-   `GET  /api/projects/:project_id/lists`  projects appear as lists of tasks

-   `POST  /api/projects/:project_id/lists/:id`  users may create lists in a project

-   `PATCH  /api/projects/:project_id/lists/:id`  users may modify lists in a project

-   `DELETE  /api/projects/:project_id/lists/:id`  users may delete lists in a project

#### PROJECTS

-   `GET  /api/users/:user_id/projects`  each user may view projects they're a part of

-   `GET  /api/teams/:team_id/projects`  members of a team may view their team's projects

-   `GET  /api/projects/:id`  if a user is part of a project, they may view that project

-   `POST  /api/projects/:id`  users may create projects

-   `PATCH  /api/projects/:id`  a project's creator may modify that project

-   `DELETE  /api/projects/:id`  a project's creator may delete that project

#### TEAMS

-   `GET  /api/users/:user_id/teams`  each user may view teams they belong to

-   `GET  /api/teams/:id`  members of a team may view their team

-   `POST  /api/teams/:id`  users may create teams

-   `PATCH  /api/teams/:id`  a team's leader may modify that team

#### COMMENTS

-   `GET  /api/task/:task_id/comments`  clicking a task pops open a window that displays all comments on the task

-   `GET  /api/task/:task_id/comments/:id`  users can see details about each comment (likes, views, author, task)

-   `POST  /api/task/:task_id/comments/:id`  users may comment on a task

-   `PATCH  /api/task/:task_id/comments/:id`  users may edit their own comments / and the project leader may edit all comments

-   `DELETE  /api/task/:task_id/comments/:id`  users may delete their own comments / and the project leader may delete all comments

#### LIKES

-   `POST  /api/comments/:comment_id/likes`  users may like a comment

-   `DELETE  /api/comments/:comment_id/likes/:id`  users may unlike a comment

#### ACTIVITIES

-   `GET  /api/tasks/:task_id/activities`  users may view the activity log for a task