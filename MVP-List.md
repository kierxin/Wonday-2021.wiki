Wonday is a clone of [Monday.com](https://monday.com/), a web application that helps teams to effectively manage their work. Projects are represented on Boards, which contain grouped lists of tasks that can be created, viewed, updated, and deleted by team members.

## 1. Hosting on Heroku (0.5 Days)

## 2. Landing Page / Authentication (1.5 Days)
* users may log in or 'get started' (sign up & then be redirected to project overview)
* already logged-in users get auto-redirected to their project's page ("board")
* users that are not logged in may only view the landing page
* a demo account will be available for quick login; has same capabilities as any logged-in user
* when signing up, users will enter full name, email, screen name, and use case
* error messages will be generated for invalid signup form input, and for invalid login credentials

## 3. Main Table (Board) (3 Days)
* users can create tasks, which are grouped (the groups are also created by the user)
* tasks have columns: people, status, due date
* task columns can be re-arranged within each group (and can be dragged and dropped to another group)
* groups and individual tasks within groups can be edited and deleted
* there's a basic search bar, which highlights character strings on the board that match the user's search (and hopefully eliminates from view any tasks and groups which don't contain any matches); case-insensitive
* users can invite more people as team members to a board by entering their email address (a sign-up link is emailed for them)

## 4. Fancier Features of Main Table (2 Days)
* groups can be collapsed
* groupings can be moved up and down (when user starts to move one, they all collapse)
* groups and tasks can be mass edited through selection
* the entire main table can be filtered to just display a list of tasks assigned to one specific person

## 5. Each Task Has Its Own Overview Popup (2 Days)
* users can click on a task to view a modal specific to the task; two sections: comments & activity log
* each comment can be edited, deleted, liked (however, users are unable to reply to specific comments)
* each comment shows who's liked the comment, and how long ago it was posted
* in a task's activity log users can see when any user has updated any of the task's columns (they can see the username of the updater, as well as which column was updated and how long ago it was updated)

## 6. Timeline View (1.5 Days)
* tasks from main table are automatically placed onto a timeline
* user can switch tabs between main table and timeline view
* timeline view displays each individual's tasks

## 7. Production ReadMe (.5 Days)

## Bonuses
* users can edit a task's timeline by dragging either end of the task on the Timeline view
* entire app searchable
* additional permissions settings for boards and columns 
    * otherwise, a leader/creator may edit and delete boards; and for tasks, everyone who can see it may also delete or edit
* integration/automation