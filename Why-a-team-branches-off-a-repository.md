# Why we branch
Agile culture is about teams being able to work loosely coupled, allowing individual team members to iterate on parts of key tasks to individually experiment, then showing these experiments to other team members for comment and then identifying and integrating the best strains of individual iteration to improve the overall shared work of a team. GitHub is a purpose-built platform to break down work into issues and then socially collaborate on each issue to improve the units of work and sustain or improve team velocity in each sprint.  Since most of the work in this course is being done in GitHub through open issues, the main repository (default, or master branch) has the backlog of work (stories). Branching allows a parallel branch to be used to try out new ideas with the intent at some point to submit them to be considered to be merged back into the master branch. There can be many parallel branches in progress (your branch, and other branches) and all who have access to a repository can see all branches. 

### What is a branch? 
A branch is a location within a repository where edits and new files can be stored without overwriting any source files or forcing any changes made on other team members. A branch functions the same as a folder created in an operating system. The initial branching only creates the new location. Nothing is stored in it until changes or new files are (staged and) pushed to the new branch. Pushing to a branch actually means saving any source file edits or new files within the created branch. 
While a branch can be used as a semi-permanent place of storage, the intended function of a branch is to collect a group of changes to a project that will eventually be tested, modified and then merged into the project itself (master/main branch).

# How branching works 
### 1. Creating a Branch
When you create a branch in your project, you're creating a storage location where you can save new changes and files with the intent to have the branch and its changes merged into the project.  Changes you make on a branch don't affect the master branch, so you're free to experiment and commit changes; your branch won't be merged until it's ready to be reviewed by someone you're collaborating with.

### 2. Adding Commits
Whenever you add, edit, or delete a ﬁle, you're making a commit, and adding them to your branch. This process of adding commits keeps track of your progress as you work on a feature branch.  Commits also create a transparent history of your work that others can follow to understand what you've done and why - otherwise when you create a pull request, the person who reviews your work will not know why.

### 3. Opening & Submiting a  ###  Pull Request 
Submit a pull request to the project owner about the changes you'd like them to consider and discuss about your commits. Pull Requests are designed to encourage and capture this type of conversation.  By incorporating certain keywords into the text of your Pull Request, you can associate issues with code.  A pull request can be accepted to be deployed into the main branch or closed (not accepted).

### 4. Merging & Deploying
Once your pull request has been reviewed and the branch passes your tests, you can deploy your changes to verify them in production.  If your branch causes issues, you can roll it back by deploying the existing master into production. If a pull request is accepted, it is merged into the master branch. 

![branching cycle](https://lh3.googleusercontent.com/lbM0l_S03KEXrjRVpdssPb1ECkqeapmeA-4fmdstj_s-bap4RovR8CZy09pa1GwT8OLKrH3gKUEN2IW1kD7KCibYoxZXgS9nU6CyrdOU7AbqnwtffygfdRgbkhC5KpZjKeFrmOhmBq9AFYZbwp9PdlIaXvDTSxBLjCyiFWRHe7vhmqyyIeV5nd_ctRRdlZ07AXsY9VFpTpt0J5SPBDGGSJPZRiOcAkbUHwatCHDXNUsOsqSCL-xMeLo0_7CF4Js4uddfjxAp0GaT1xAa5ELnRH3LHfTlSN0bCjKzgv8EHupBzZ6T4HQ6sLYaemxrzwEOCIsb-sbeCOsMP1fPaU2rSV6icS2BhR88Ri-PHN1nyJvF68ckYtq1wqbBk6pR37MSmKj5ZqG7LeThoFI7cB-lFEeAgFtUsrLliQtSrUFbDCZEmIqDlj6TNO1argxqLXyhAr2pvZw9PB_KQ6yCDJKM9hOPPkKsbfiEkGyu80-7u-VCETSbNp2vht2edxDIj15WdcbaEFs21XVI3aQzjsRqKKHaitzdc8f1hiVHU9TBBXE2H-ZtBNxeC5sPTc2aqCxELA_vhassGZIddnLxYLzEbQm1XY-TirRjgIf7DX7hRIsGxr0W2xg-rj9kMCvH3IizaaHlancgCDtsDFeBNxzbpW_ASrL962Y=w658-h635-no)

