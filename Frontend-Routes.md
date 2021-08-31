> Note: I wasn't sure how granular to get with these so I just ended up including every single visible element I wanted to include in my clone...?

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

> Note: I'll only do `/workspaces/workspaceId` if I'm running ahead of schedule while doing my 3rd or 4th [Wonday MVPs](https://github.com/kierxin/Wonday/wiki/MVP-List). The Workspace components would have very similar Board counterparts (for example, Board also has editable title and description fields, as well as a members list).

> Note: I wasn't sure whether to have a separate path for the Timeline View (as opposed to the Main Table View that's the default for viewing a Board). In my list below, both are accessible at the `/boards/:boardId` path. On Monday.com, the Timeline View has its own path, but to me it makes more sense to just have them both associated with the same path and use conditional rendering to choose which View (component) to display. But maybe there's an important reason why Monday chose to give them unique URLs...? But then, maybe it has to do with the fact that they've got several Views, whereas I would only have the two. Not sure. (Also, I suppose Monday's `boardContentOptionsBar` is different depending on the View, whereas I intend to have the same bar for each View.)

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
            * `mainTableViewContent` (IF in Main Table View)
                * groups
            * `timelineViewContent` (IF in Timeline View)
            * WORK IN PROGRESS! (If this sentence is still here, then I forgot to finish this design doc!)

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



