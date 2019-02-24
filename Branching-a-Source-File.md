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
Acceptance Criteria for the group project will go through a series of forks in order to demonstrate common use of branching a repository to make edits. There will be as many source files in the branch as there are stories. Edited files by each team member is then pushed to a new branch created in the fork. This is reviewed by the whole team during a pull request and changes are added or reverted into the original branch and file. The edits, once merged, are now permanent and show to all team members.

### In general the process will follow this outline:
1. The product manager creates a new file in the standard master branch of their team repository. This file will be named for the story being defined "[team name] acceptance criteria [story number]
3. Each team member in will create a new branch called "[team member name] Edits [Year + Month]"
4. Each team member will add their version of story# [story number] to the file created in step 1, saving these edits in their branch. 
5. The edits from step 4 are staged and pushed to the branch created in step 3 and a pull request is made to the Team Lead.
6. The Team lead provides the pull request and reviews changes made. 
7. Changes can be discussed and altered using github's threaded discussion and alert tools. 
8. Once the team lead has chosen a branch with the edits they prefer, they will then merge that branch into the master source file, finalizing only the changes from the chosen branch. 
9. Once the story has been finalized and agreed upon by the team, the info from the story is then copied into Github's actual story tracking system.
10. This entire process is completed at least once per story within their acceptance criteria.

#Assignment Language
###Preparing   Source Files
• The product manager creates a new ﬁle in the standard master branch of their team repository. This ﬁle will be named for the story being deﬁned "[team name] acceptance criteria [story number]" 
###Creating   a Branch
• Each team member in   will create a new branch called "[team member name] Edits [Year + Month]"
###Adding   Commits
• Each team member will add their version of story# [story number] to the ﬁle created in step 1, saving these edits in their branch. • The edits from step 4 are staged and pushed to the branch created in step 3 and a pull request is made to the Team Lead.
###Opening &   Submiting a   Pull Request
• The Team lead provides the pull request and reviews changes made. • Changes can be discussed and altered using github's threaded discussion and alert tools.
###Merging &   Deploying
• Once the team lead has chosen a branch with the edits they prefer, they will then merge that branch into the master source ﬁle, ﬁnalizing only the changes from the chosen branch. • Once the story has been ﬁnalized and agreed upon by the team, the info from the story is then copied into Github's actual story tracking system. • This entire process is completed at least once per story within their acceptance criteria.
