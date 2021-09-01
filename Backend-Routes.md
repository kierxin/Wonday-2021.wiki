## HTML

- `GET /` `StaticPagesController#Root`

## API Endpoints

#### SESSION

-   `POST  /api/session`  login

-   `DELETE /api/session`  logout

#### USERS

-   `GET  /api/users/:id`  if @user == current_user, shows user's most recently viewed board

-   `GET  /api/tasks/:task_id/users`  return list of users assigned to a specific task

-   `GET  /api/boards/board_id/users`  return list of users working on a specific board

-   `POST  /api/users`  sign up a new user; if referred via email, redirect to board; else, direct to make new workspace

-   `PATCH  /api/users/:id`  edit a user (only if @user == current_user)

-   `DELETE  /api/users/:id`  a user may delete their own account

#### TASKS

-   `GET  /api/users/:user_id/tasks`  users may filter tasks by user assigned to do them

-   `GET  /api/boards/:board_id/tasks`  view all of a board's tasks

-   `POST  /api/lists/:list_id/tasks/:id`  users may create tasks, which are grouped in lists

-   `PATCH  /api/lists/:list_id/tasks/:id`  users may modify tasks, which are grouped in lists

-   `DELETE  /api/lists/:list_id/tasks/:id`  users may delete tasks, which are grouped in lists

#### COLUMNS

-   `POST  /api/tasks/task_id/columns/:id`  users may create columns, which belong to tasks

-   `PATCH  /api/tasks/task_id/columns/:id`  users may modify columns, which belong to tasks

-   `DELETE  /api/tasks/task_id/columns/:id`  users may delete columns, which belong to tasks


#### CELLS

-   `PATCH  /api/tasks/:task_id/columns/:column_id/cells/:id`  users may update a cell for a task, under a specific column


#### LISTS

-   `GET  /api/boards/:board_id/lists`  boards appear as lists of tasks

-   `POST  /api/boards/:board_id/lists/:id`  users may create lists in a board

-   `PATCH  /api/boards/:board_id/lists/:id`  users may modify lists in a board

-   `DELETE  /api/boards/:board_id/lists/:id`  users may delete lists in a board

#### BOARDS

-   `GET  /api/boards/:id`  if a user is part of a board, they may view that board

-   `POST  /api/boards/:id`  users may create boards

-   `PATCH  /api/boards/:id`  a board's creator may modify that board

-   `DELETE  /api/boards/:id`  a board's creator may delete that board

#### WORKSPACES

-   `POST  /api/workspaces/:id` a user who doesn't already have a workspace may create one (a board is automatically created to go with it; user is redirected to board's index on workspace creation)

-   `PATCH  /api/workspaces/:id` the leader of a workspace may modify that workspace

-   `DELETE  /api/workspaces/:id` the leader of a workspace may delete it

#### COMMENTS

-   `GET  /api/task/:task_id/comments`  clicking a task pops open a window that displays all comments on the task

-   `POST  /api/task/:task_id/comments/:id`  users may comment on a task

-   `PATCH  /api/task/:task_id/comments/:id`  users may edit their own comments / and the board leader may edit all comments

-   `DELETE  /api/task/:task_id/comments/:id`  users may delete their own comments / and the board leader may delete all comments

#### LIKES

-   `POST  /api/comments/:comment_id/likes`  users may like a comment

-   `DELETE  /api/comments/:comment_id/likes/:id`  users may unlike a comment

#### ACTIVITIES

-   `GET  /api/tasks/:task_id/activities`  users may view the activity log for a task