# Frontend Routes

## Organization for Frontend Components:

* Root
    * App
        * **LandingPage** 
            * `NavHeader`
            * `LandingContent`
            * `CallToAction`
        * **[ MainComponent ]**

***

## LandingPage (visible only to logged-out users)
* `/` 
    * `NavHeader`
        * `Logo`
        * `NetworkingLinks`
        * `LoginBtn`
        * `GetStartedBtn`
    * `LandingContent`
    * `CallToAction`
* `/login`
    * `login form`
* `/signup`
    * `signup form`

***

## MainComponent (visible only to logged-in users)

> Note: In the following list, I've factored in the ability to create/view different workspaces. However, I plan to make it possible for one user to have multiple workspaces only if there seems to be enough time to do that after I've done all the board functionality (boards would belong to workspaces). If I don't have the time to have multiple workspaces, then there will still be the `workspaceSidebar` but there will not be a `workspaceDropdown` or `/workspaces/:workspaceId`.

* `/boards/:boardId` the main part of the page
    * `workspaceSidebar`
        * `workspaceSidebarCollapseBtn`
        * `workspaceSettingsOption` click to go to /workspaces/:workspaceId
        * `workspaceDropdown` 
             * `myWorkspaces`
             * `addWorkspaceOption` click to open _workspaceCreationModal_
             * `createWorkspaceOption`
        * `addBoardOption` click to open _boardCreationModal_
        * `boardsList` click a list item to switch boards
    * `boardContainer`
        * `boardHeading`
            * `boardTitle` text input; click to edit title
            * `boardDescription` text input; click to add/edit description
            * `addBoardMembersBtn` click to open _inviteByEmailModal_
            * `boardSettingsBtn` click to view options list
                * `boardMembers`
                * `lastSeen`
                * `boardActivity`
                * `deleteBoard`
            * `viewsNavBar` click a view to switch to it
                * `mainTableBtn`
                * `timelineBtn`
        * `boardContent`
            * `boardContentOptionsBar`
                * `addItemBtn`
                * `addItemDropdownBtn`
                    * `addGroupOption`
                * `boardContentSearchBar`
                * `filterByPerson`
            * `group`

### Modals



