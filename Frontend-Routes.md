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

> Note: I'd only do `/workspaces/workspaceId` if I was somehow running ahead of schedule while doing my 3rd or 4th [Wonday MVPs](https://github.com/kierxin/Wonday/wiki/MVP-List). The Workspace components would have very similar Board counterparts (for example, Board also has editable title and description fields, as well as a members list).

> Note: I wasn't sure whether to have a separate path for the Timeline View (as opposed to the Main Table View). In my list below, both are accessible at the `/boards/:boardId` path. On Monday.com, the Timeline View has its own path, but to me it makes more sense to just have them both associated with the same path and use conditional rendering to choose which View (component) to display.

* `/boards/:boardId` the main part of the page
    * `workspaceSidebar`
        * `workspaceSidebarCollapseBtn`
        * `workspaceSettingsOption` click to go to /workspaces/:workspaceId
        * `addBoardOption` click to open _boardCreationModal_
        * `kirasAngelListIcon`
        * `kirasLinkedInIcon`
        * `kirasGitHubIcon`
        * `kirasPortfolioIcon`
        * `boardsList` click a list item to switch boards
    * `boardContainer` flexbox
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
            * `mainTableViewTab` (IF in Main Table View)
                * `taskTitleBar` left-sidebar with higher z-index; on horizontal page scroll, has bg-color of white and opacity .9
                    * `groupHeading`
                        * `groupDragBtn`
                        * `groupDropdownBtn` click to view options
                            * `groupOptions` collapseThisGroup, collapseAllGroups, selectAllTasks, addGroup, changeGroupColor, deleteGroup
                        * `groupTitle` text-input; click to edit
                            * `taskTitle` draggable; text-input; must hover for editTaskTitleBtn, then click that to edit title; else, opens _taskModal_
                            * `editTaskBtn`
                            * `taskConversationBtn` shows number of comments on task; click to open _taskModal_
                * `groupColumnsContainer` flexbox; side-scrolls once there's horizontal overflow; gains 100% width on scroll & leaves document flow; lower z-index
                    * `taskColumnsContainer`
                        * `taskColumnsHeader` flexbox; identical in width to taskColumnsMain (changing one changes the other also)
                            * `taskColumnName` text-input; click to edit
                            * `addColumnsBtn` click to open _addColumnsModal_
                        * `taskColumnsMain` flexbox; identical in width to taskColumnsHeader (changing one changes the other also)
                            * `taskColumn` click to open relevant _taskColumnModal_; also, taskColumn has a set min-width: if total width of taskColumns exceeds ~40% of boardContainer width, boardContent has overflowed horizontally and boardHeading should be re-sized
                * `addTaskOption` text-input; click to edit
                    * `addTaskBtn` click to create task
            * `timelineViewTab` (IF in Timeline View); displays all tasks which do have a value for the 'timeline' taskColumn
                * `timelineViewContainer` CSS grid; displays current month, past 6 months, & next 12 months
                    * `timelineViewSidebar` flexbox; flex-direction: column
                        * `timelineViewSidebarCollapse`
                        * `timelineViewSidebarUserbox` height must adjust to user's userTimeline
                    * `timelineViewMain` grid
                        * `monthsHeader`
                        * `userTimeline`
                            * `userTimelineSummary` displays user's name, startDate of earliest task, endDate of final task, & number of days between startDate and endDate
                            * `userTimelineItem`
            * `boardHeadingCollapseBtn` click to toggle boardHeading (height: 0)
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



