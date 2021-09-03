Wonday is a clone of [Monday.com](https://monday.com/), a web application that helps teams to effectively manage their work. Projects are represented on Boards, which contain grouped lists of tasks that can be created, viewed, updated, and deleted by team members.

## 1. Hosting on Heroku (0.5 Days)

## 2. Landing Page / Authentication (2 Days)
* users may log in or 'get started' (sign up & then be redirected to project overview)
* already logged-in users get auto-redirected to their project's page ("board")
* users that are not logged in may only view the landing page
* a demo account will be available for quick login; has same capabilities as any logged-in user
* when signing up, users will enter full name, email, screen name, and use case on a single sign-up page (rather than multi-page auth)
* error messages will be generated for invalid signup form input, and for invalid login credentials

## 3. Workspaces and Boards (2 Days)
* a user who doesn't belong to any workspace may create a workspace; that workspace comes with a default, blank board
* a workspace must always have at least one board (which may be blank/empty)
* users who are designated as a leader of a workspace may edit and delete the workspace
* users who are designated as a leader of a workspace may create, edit, and delete anything in the workspace (boards, groups, tasks)
* users can invite more people as team members to a board by submitting their email address (a sign-up link is emailed for them)

## 4. Tasks and Groups (3 days)
* anyone with access to a workspace may create a group
* all users with access to a workspace can create, edit, add tasks to, and remove tasks from groups in the workspace
* the creator of a task may create, edit, and delete that task; (note that a workspace leader may also do these actions)
* if a group has no tasks, any user may delete it; otherwise, a workspace leader may delete it
* tasks can be re-arranged within each group (and can be dragged and dropped to another group); anyone may do this
* groups can be collapsed
* group can be moved up and down the board, which re-orders the appearance of groups (when a user starts to move one group, they all collapse); anyone may do this

## 5. Tasks Have Columns (2 days)
* there are three column types: people, status, due date
* any user assigned to a task via its 'people' column may edit that task
* the board's creator may add and delete columns; everyone with access to the board may add or edit the column value for a task
* when a column is added or deleted for a task or group, it is added or deleted for every task and group on the board

## 6. Board Filter and Search (1 day)
* the entire board can be filtered to just display a list of tasks assigned to one specific person
* the board has a basic search bar; on user input, character strings on the board that match the user's search are highlighted, and any tasks and groups which don't contain any matches are eliminated from view ; case-insensitive

## 7. Production ReadMe (.5 Days)

## Bonuses
* each task has its own modal view, where users may comment on the task
    * a user may create, edit, and delete their own comment
    * workspace leaders may delete any comment
    * users can like comments, and see who else has liked a comment
    * users can see how long ago each comment was created/last edited
* Timeline View:
    * tasks from main table are automatically placed onto a timeline
    * user can switch tabs between main table and timeline view
    * timeline view displays each individual's tasks
    * users can edit a task's timeline column value by dragging either end of the rendered task component on the Timeline view
* groups and tasks can be mass edited through selection
    * perhaps only workspace leaders can do this, or all users can mass edit the tasks that they are normally permitted to edit
* entire app searchable
* upon creating a new workspace, a modal prompts user to invite team members
* integration/automation