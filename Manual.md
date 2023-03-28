# Table of contents
1. [License and usage](#license-and-usage)
   1. [License check](#license-check)
   2. [Purchase and duration of license](#purchase-and-duration-of-license)
   3. [License activation](#license-activation)
2. [Features](#features)
3. [Paid features](#paid-features)
3. [Manual installation](#manual-installation)
4. [Configuration](#configuration)
    1. [General configuration](#general-configuration)
    2. [Global](#global-configuration)
       1. [Notifications](#notifications)
    3. [Project](#project-configuration)
        1. [Defaults for a new project](#defaults-for-a-new-project)
        2. [Project general configuration](#project-general-configuration)
            1. [Parent branch mode](#parent-branch-mode)
        3. [Automatic fetch exclusions](#automatic-fetch-exclusions)
    4. [Repository configuration](#repository-configuration)
5. [Cache invalidation](#cache-invalidation)
6. [Troubleshooting](#Troubleshooting)

# License and usage
Plugin is developed and delivered in [freemium model](https://en.wikipedia.org/wiki/Freemium).

License text is available in [plugin configuration](#general-configuration)` > About > License` tab

All features available before 500.x.y version will stay free and receive fixes and occasional updated. [Features](#features) marked as paid
as available upon purchasing license using [Jetbrains Marketplace](https://plugins.jetbrains.com). 

## License check
License is checked using APIs provided by [Jetbrains Marketplace](https://plugins.jetbrains.com).
Result of last check is available in [plugin configuration](#general-configuration)` > About > Plugin Information` tab.

## Purchase and duration of license
Duration of license depends on type of your purchase made via [Jetbrains Marketplace](https://plugins.jetbrains.com).
Details on how each type of license available works are described in [Marketplace Docs](https://plugins.jetbrains.com/docs/marketplace/license-types-and-schemes.html)

## License activation
Due to dynamic nature of some features (for example [blame](#git-blame-display-paid)) it may be necessary to restart IDE
after license purchase.

# Features
1. [Git status display](#git-status-display)
2. [Not committed changes tracker](#not-committed-changes-tracker)
3. [Git blame display](#git-blame-display)
   1. [Git blame display (Paid)](#git-blame-display-paid)
4. [Automatic fetch](#automatic-fetch)
5. [Behind tracker](#behind-tracker)
6. [Commit dialog branch completion](#commit-dialog-branch-completion)
7. [Commit dialog gitmoji completion](#commit-dialog-gitmoji-completion)
8. [Commit message validation](#commit-message-validation)
9. [Recent branches switcher](#recent-branches-switcher)
10. [Branch cleanup](#branch-cleanup)
11. [Push selected tags](#push-selected-tags)
12. [Issue Navigation integration](#issue-navigation-integration)
13. [Git Extender integration](#git-extender-integration)
14. [Repository links (Paid)](#repository-links)

# Paid features
1. [Git blame display (Paid)](#git-blame-display-paid)
2. [Repository links (Paid)](#repository-links)

### Git status display
Git status shows the following information:
* number of ahead / behind commits for current branch
* current branch
* tags on HEAD

Information is displayed in these locations:
* Project View - ahead / behind, branch name, tags on HEAD
    * ![status-project-view](manual_assets/status-project-view.png)
* status bar - ahead / behind
    * ![status-status-bar](manual_assets/status-status-bar.png)

Numbers for ahead and behind are based on number of commits not present in each of the branches.
This information is obtained from output of `git rev-list <current-ref>...<parent-ref> --left-right` command.

Information presentation depends on the selected [parent branch mode](#parent-branch-mode):
1. if parent-ref is a remote tracking branch of a current branch
    * simple branch name is displayed
    * ahead shows number of not yet pushed commits
    * behind shows number of remote commits not present in local branch
2. if parent-ref is a remote branch not tracking current branch (possible with Auto or selected parent modes)
    * extended branch name is displayed
        * `<current branch> -> <parent branch>` when both branches have the same remote
        * `<current branch> -> <parent remote>/<parent branch>` when both branches have different remotes
    * ahead shows number of commits from a current branch not present in remote parent branch
    * behind shows number of commits on a remote parent not present in the current branch

### Not committed changes tracker
Shows committed changes:
* number of changes
* status (clean / dirty)

Information is displayed in following locations:
* Project View - number for changes
    * 2 Δ - means there are two changes
    * ∅ - no changes / clean
* Status bar 
    * icon indicator for quick glance
    * number of changes / clean

Icons mapping to states:
* clean ![no_changes light orb icon][no-changes-icon-light] / ![no_changes_dark_orb_icon][no-changes-icon-dark]    
* dirty ![changes light orb icon][changes-icon-light] / ![changes_dark_orb_icon][changes-icon-dark]    

### Git blame display
Git blame shows the following information for the current line in editor:
* author
* date and time
* commit subject

Git blame can be displayed as:
* editor inline for current line
    * ![blame-editor-inline.png](manual_assets/blame-editor-inline.png)
* status bar widget
    * ![blame-status-bar.png](manual_assets/blame-status-bar.png)

More detailed information about the line commit is available with `Show Blame Details` action:
* commit hash
* full message
* additional links that:
    * open Git Log
    * show affected files
    * copy commit hash 

![blame-editor-popup.png](manual_assets/blame-editor-popup.png)

### Git blame display Paid
This is a **paid feature**. You need to set up [Issue Navigation](#issue-navigation-integration).

Issue references available in inline blame become clickable links.
![issue-navigation-blame-link.png](manual_assets/issue-navigation-blame-link.png)

### Automatic fetch
Runs git fetch at fixed intervals.

### Behind tracker
Shows notification when behind count of current branch changes and is non-zero.

### Commit dialog branch completion
Provides the following types of completion when editing commit message:
* current branch name
* pattern

Pattern based completion uses regular expression capture groups. Output consists of concatenation of input captured by each group.
For example, regular expression `(\w+-\d+).*` matched against input `JIRA-123_some_task` will provide completion item `JIRA-123`

![completion-branch.png](manual_assets/completion-branch.png)

### Commit dialog gitmoji completion
Provides gitmoji completion when editing commit message. It is disabled by default.
In addition to completing by name it also takes into account descriptions of the gitmoji.
Completion inserts either Markdown or Unicode, depending on configuration.

![completion-gitmoji.png](manual_assets/completion-gitmoji.png)

### Commit message validation
Before commit checks can verify whether a commit message:
* contains reference to issue referenced by branch name
* matches a regular expression

![commit-message-validation-dialog.png](manual_assets/commit-message-validation-dialog.png)
![commit-message-validation-config.png](manual_assets/commit-message-validation-config.png)

### Recent branches switcher
Keeps track of 5 most recently used local branches for a repository and providers `Switch Recent Git Branches` action to show popup
that allows fast switching. Popup entries ordering is from least recently used.

![recent-branches-switcher.png](manual_assets/recent-branches-switcher.png)

### Branch cleanup
Detects merged and non-merged but stale branches. Cleanup can be executed manually from `Git / GitToolBox / Git Branches Cleanup`
or automatically. Branches can be excluded using glob patterns.

![branch-cleanup-dialog](manual_assets/branch-cleanup.png)

### Push selected tags
List tags on current branch and select which ones should be pushed. They can be also force-pushed.

![push-tags-on-branch.png](manual_assets/push-tags-on-branch.png)

 
### Issue Navigation integration
Plugin integrates with IDE `Version Control / Issue Navigation`. The moment it is configured following feature becomes active:
* clickable issue links inside [blame details](#git-blame-display)
    * ![issue-navigation-blame-popup.png](manual_assets/issue-navigation-blame-popup.png)  
* highlighted issue number in line blame
    * ![issue-navigation-blame-highlight.png](manual_assets/issue-navigation-blame-highlight.png)
    * [paid feature](#git-blame-display-paid) makes the links clickable
* action to open issue that current line / branch refers to `<context menu> / Git / Open Issue Link`
    * ![issue-navigation-action.png](manual_assets/issue-navigation-action.png)
    * clicking the action opens navigation popup
    * ![issue-navigation-action.png](manual_assets/issue-navigation-popup.png)

### Git Extender integration 
Can be selected as update action executed from [behind tracker](#behind-tracker) popup.

### Repository links
This is a **paid feature**.

Following repositories are supported:
* Bitbucket (Cloud & Server)
* GitHub
* GitLab

You can open or copy browser link to file (and to exact line in file when used from editor).
![links-context-menu.png](manual_assets/links-context-menu.png)

It is also possible to copy link from browser and a notification in IDE will appear which allows to open given file in IDE.
For example:
1. Copy a link from browser to clipboard, for example:
    * `https://bitbucket.org/user/repository/src/a2bda0f550dd43111145b9f4a03e331f049dec28/test.txt#lines-4`
2. After switching back to IDE you will get a notification with link to open editor from that link
    * ![reverse-link-navigation-notification.png](manual_assets/reverse-link-navigation-notification.png)

# Manual installation
To install manually from distribution artifact downloaded from `https://plugins.jetbrains.com` you must
select entire zip archive in `Install Plugin from Disk...` dialog.

If you select only main jar file you will get `NoClassDefFoundError`s when running IDE.

<img width="686" alt="image" src="https://user-images.githubusercontent.com/464103/175891873-2e49c5ed-9d39-4380-b4aa-6995971fd134.png">

# Configuration
Global configuration applies to IDE, project configuration applies to a project only.

## General configuration
For most of the features to work repository roots must be correctly configured in:
* File / Settings / Version Control
* IntelliJ IDEA / Preferences... / Version Control

### Windows/Linux configuration locations
* File / Settings / Appearance & Behavior / Notifications
* File / Settings / Editor / Color Scheme / GitToolBox Colors
* File / Settings / Version Control / GitToolBox
* File / Settings / Version Control / GitToolBox / GitToolBox Project

### MacOS configuration locations (with project open)
* IntelliJ IDEA / Settings... / Appearance & Behavior / Notifications
* IntelliJ IDEA / Settings... / Editor / Color Scheme / GitToolBox Colors
* IntelliJ IDEA / Settings... / Version Control / GitToolBox
* IntelliJ IDEA / Settings... / Version Control / GitToolBox / GitToolBox Project
 
## Global configuration

### Notifications
Notifications shown by the plugin can be configured on `Appearance & Behavior / Notifications` IDE config page.

#### Notable notification groups
* GitToolBox actions info - feedback from plugin actions
* GitToolBox blame - unregistered Git roots prompt
* GitToolBox fetch info - auto-fetch success prompt

#### How to mute notifications
Group can be muted (no notifications and entries in tool window) by selecting follow options

IDE **2022.1+**:
* Popup type: No popup
* Show in tool window - disabled

IDE **2021.3+**:
* Popup type: No popup
* Log - disabled

## Project configuration

### Defaults for a new project
Default configuration for newly created projects can be setup with standard IDE functionality available under:

### Project general configuration

#### Parent branch mode
There are following modes available:
1. Auto - if `Task Management` plugin is enabled then get tracked branch of tasks parent branch, use tracked branch of current branch otherwise
2. Tracked remote - tracked branch of current branch
3. Selected parent - tracked branch of selected local branch. Branch selection goes through steps:
    1. if branch name contains `/` then match against names of remote branches prefixed with remote
    2. else find local branch with given name and use it's remote branch as parent

### Automatic fetch exclusions
Under `GitToolBox Project` settings open the `Auto Fetch` tab and add your repository with the **plus** sign.
Afterwards mark the repository in the list and add the remote you want to exclude with the **plus** sign again.

Exclusions are applied according to following rules:
* If a repository without remotes is configured, the whole repository is excluded
* If a repository with remotes is configured, only those remotes are excluded

Exclusions apply only to automatic fetch, they do not influence fetch actions.

## Repository configuration
This is used by **paid features**.

There are two levels on configuration. On application level you can configure how repository type is detected based on fetch uri.
![repo-configuration-app.png](manual_assets/repo-configuration-app.png)

On project level you can see which type was detected based on settings on app level.
![repo-configuration-project.png](manual_assets/repo-configuration-project.png)

# Cache invalidation
Since 500.0.1 it is possible to invalidate plugin caches with `File / Invalidate Caches...`.
There is no need to select any specific item under **Optional** section.

# Troubleshooting
Commonly raised questions and issues

## Inline blame does not work in git directory
This might be caused by missing configuration, see [general configuration](#general-configuration)

## Login popup is shown every few minutes
Related to [automatic fetch](#automatic-fetch). First see if running `Git / Fetch` also shows the pop-up. 
If is does either save login information or just disable automatic fetch for the project in `GitToolbox Project` settings.

## Enable diagnostic mode
1. Open `Help > Find Action...` and search for `Registry`. 
2. Find `zielu.gittoolbox.diagnostic.mode` and enable it

There is new tab called `Diagnostic` available on `GitToolBox Project` config page displaying information 
which might be useful when investigating issues.

## Logging
Plugin can log additional diagnostic information to help with issues investigation. All categories can be used in any combination.

### Debug logging
Add following line to `Help / Debug Log Settings...`
```
#zielu.gittoolbox
```
### Accessing logs
There is an action to open directory containing the logs `Help / Show Log in...`

[no-changes-icon-light]: manual_assets/changes-none.svg
[no-changes-icon-dark]: manual_assets/changes-none_dark.svg
[changes-icon-light]: manual_assets/changes-present.svg
[changes-icon-dark]: manual_assets/changes-present_dark.svg
