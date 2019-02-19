### Intro
Branching allows team members to individually make edits to a source file without overwriting the file in the repository. This is useful for when changes are needed but must be confirmed or discussed before merging edits into the master branch source file. The default location that files are stored is called the master branch. When a branch is created by a team member, they can store changes to any file in their new branch. This allows them to edit while the original file is still in use or referenced by the other team members. Once changes are completed, the team reviews those changes against the source file and merges or cancels the changes. Merging will overwrite the source file with those changes.

### Branch Vocabulary
* Source File- The original copy of any file that will end up being edited within the forking process.
* Branch- A sub category (folder, location) of a repository, where edits made are stored but not applied to the source files. 
* Staging- Organizing and tagging edits as a group that is ready to be placed in a repository branch.
* Pushing- Applying staged changes to a repository branch for others to view and work with.
* Pull Request- A request for file edits on a chosen branch to be reviewed against source files for review.
* Merge- The act of taking file edits from a chosen branch and then applying them to the original source files, finalizing the changes.


### Class Acceptance Criteria Branching
Acceptance Criteria for student group projects will go through a series of forks in order to demonstrate common use of branching a repository to make edits. The edited file is then pushed to the new branch created in the fork. This is reviewed during a pull request and changes are added or reverted into the original branch and file. The edits, once merged, are now permanent and show to all team members.

### In general the process will follow this outline:
1. The team creates a new file in the standard master branch of their team repository.
2. Team members decide order with those least confident in Github use going later.
3. The first team member in rotation will create a new branch called "[team member name] Edits [Year + Month]"
4. This team member will make edits to the file, adding any acceptace criteria they are confident one. 
5. The edits from step 4 are staged and pushed to the new edits branch and a pull request is made to the Team Lead.
6. The Team lead provides the pull request and reviews cahnges made. 
7. If changes are not appropriate, the team member in rotation is notified and another set of changes are provided. 
8. Once changes are agreed between team lead and member in rotation, a merge request is completed by the Team Lead, finalizing the changes made. 
9. The next Team member makes edits to the file (which now included all prior merged edits) and completes steps 3 - 5 and the Team Lead will repeat steps 6-8. This is repeated with each team member and the Team Lead will make a last round of changes to finalize the acceptace criteria, merging changes made (as they are Team Lead). 
10. The final file is confirmed acceptable in chat by all team members and then is considered ready to implement into a Kanban trackable state (issues, milestones, etc).
