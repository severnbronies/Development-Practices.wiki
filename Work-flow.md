# Work flow

Severn bronies use the agile git flow system, with rebasing to incorporate upstream changes.

The process works as thus:
1. An issue is raised
2. A developer takes the issue and starts a feature branch off of dev<sup>1</sup>
3. The developer commits to this branch as much as they wish
  * Developers are encouraged to make many commits and try things out
4. When a developer is finished they rebase their work to tidy it up
  * Rebasing *should* be used to remove cluttered commits, changes that where reverted and merge small fixes into where they should be
  * Rebasing *should not* be used to squash commits down without regard for what the commits do.
5. The developer pushes their feature branch and creates a pull request back to dev<sup>1</sup>
  1. If their is a merge conflict the developer shall pull down the changes from dev<sup>1</sup> down into their branch using a rebase
6. The code is reviewed then merged
