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

* `/boards/:boardId` the main part of the page
    * `workspaceSidebar`
        * `workspaceSidebarCollapseBtn`
        * `workspaceSettingsOption` click to go to /workspaces/:workspaceId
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
* `workspaces/:workspaceId`
    * `workspaceBanner`
    * `workspaceHeading`
        * `workspaceTitle` text-input; click to rename title
        * `workspaceDescription` text-input; click to add/edit description
    * `workspaceMain`
        * `workspaceTabs`
            * `workspaceBoards`
            * `workspaceMembers`
        * `workspaceContent` list; items displayed depend on which of the workspaceTabs is active
### Modals



