# Work flow

Severn bronies use the agile git flow system, with rebasing to incorporate upstream changes.

# Feature development

1. An issue is raised
2. A developer takes the issue and starts a feature branch off of `dev`
    * The feature branch must start with `feature/`
3. The developer commits to this branch as much as they wish
    * Developers are encouraged to make many commits and try things out
4. When the developer is finished they rebase their work to tidy it up
    * Rebasing **should** be used to remove cluttered commits, changes that where reverted and merge small fixes into where they should be
    * Rebasing **should not** be used to squash commits down without regard for what the commits do.
5. The developer pushes their feature branch and creates a pull request back to dev
    * If there is a merge conflict the developer shall pull down the changes from `dev` down into their branch using a rebase
6. The code is reviewed then merged

The feature branch can be pushed at any time eg for backup, review or collaboration. Though care must be taking when rebasing pushed branches to insure it doesn't cause anyone working with you issues.

# Hot fixes procedure
Hot fixes are fixes to the system as it is live, they follow the same procedure as above except:
* They branch out from master 
* They are merged back into master
* After being merged into master they are merged into dev
  * When merging into dev it is no longer possible to rebase to resolve conflicts (as the commits now already exist on master) hence a merge should be used. Only one merge is allowed though, if more conflicts arise the work must be rewound and remerged.
