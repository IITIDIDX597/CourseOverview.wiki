### Intro
Branching allows team members to individually make edits to a source file without overwriting the file in the repository. This is useful for when changes are needed but must be confirmed or discussed before merging edits into the master branch source file. The default location that files are stored is called the master branch. When a branch is created by a team member, they can store changes to any file in their new branch. This allows them to edit while the original file is still in use or referenced by the other team members. Once changes are completed, the team reviews those changes against the source file and merges or cancels the changes. Merging will overwrite the source file with those changes.

### Branch Vocabulary
* **Source File** The original copy of any file that will end up being edited within the forking process.
* **Branch** A sub category (folder, location) of a repository, where edits made are stored but not applied to the source files. 
* **Staging** Organizing and tagging edits as a group that is ready to be placed in a repository branch.
* **Pushing** Applying staged changes to a repository branch for others to view and work with.
* **Pull Request** A request for file edits on a chosen branch to be reviewed against source files for review.
* **Merge** The act of taking file edits from a chosen branch and then applying them to the original source files, finalizing the changes.


### Class Acceptance Criteria Branching
Acceptance Criteria for the group project will go through a series of forks in order to demonstrate common use of branching a repository to make edits. There will be as many source files in the branch as there are stories. Edited files by each team member is then pushed to a new branch created in the fork. This is reviewed by the whole team during a pull request and changes are added or reverted into the original branch and file. The edits, once merged, are now permanent and show to all team members.

### In general the process will follow this outline:
01. The product manager creates as many new sources as stories in the standard master branch of their team repository. This files will be named for the stories being defined "[team name] acceptance criteria [story number]
02. Each team member in will create a new branch called "StudentLastName_AcceptanceCriteria"
03. Each team member will edit the source file for each story# [story number] and save those edits within the branch they created in step 2. 
04. The edits from step 4 are staged and pushed to the branch created in step 3 and a pull request is made to the Team Lead.
05. The Team lead provides the pull request and reviews changes made. 
06. Changes can be discussed and altered using github's threaded discussion and alert tools. 
07. Once the team lead has chosen a branch with the edits they prefer, they will then merge that branch into the master source file, finalizing only the changes from the chosen branch. 
08. Once the story has been finalized and agreed upon by the team, the info from the story is then copied into Github's actual story tracking system.
10. This entire process is completed at least once per story within their acceptance criteria.

# Tutorial

![stating point](https://lh3.googleusercontent.com/fIQKp-IlmxvWQWTeB5ParCHVSYDkxfBtQhplZNomIaXYuwcTq3FV4LyPLqc5cjTkqQM2eN-PPs2O3VWXFYxcLei91nh0-IYsCgRb1Op5GXh2WuK3YJsBHrtAPk0FTI433vfTL7M0wqH35eWUcGXwmeowCNucZdKKor6T81CSHK48yHb1NppHVf5qELDPVAKJcy7KGQdfpNs3oBxdKCAV1FGO2TSVXoJccDvilGeQE7OYRT5_wtgxv5DaLXtGu7x90fdLtyl96u3mvbi0RE3Ae5xHU5mgwc3C1BFDUUxfwOzggXUmTIEbSw19E0KPlaPVmPayKjQKvTLvgxb8vlA6t-99z3lexE_Fikc3__Aqqfo3e-eN_TzPEAcYiZP9K69KCOER3wcdSbUNRYNsBPuUrnEkzjt3Ri6m1pgItLnIHjYig_M1gmDB60UcxsGi2gJZu3xUSMpxJK-wQSiI62zeHNHvbvWOIpUlEV8Ycphvn6fCSZW1V0X-Z3yVnJKhG6xTRToCIi-M6336GR6YGIWf-3SQYvOeDs6XocrqdKPR51ANiyOWIFyCdUnd8dLRdEUEI3-oJbJL0OFRdsTZmmxpa1NrOEnzwkY_tDEpyUm4-rSxgcJTNAEnn8YpzykdekqyQrUhLkZAlHryJdJqXdfvefb4AGU-fi8=w993-h445-no)
#1. We have a source file that we're going to edit. The pencil icon allows you to make edits. We will be committing changes to a new branch. 

![branch 1](https://lh3.googleusercontent.com/EvXGSd-XYBtQ2ryrT0m6DZpOmo7dr_YDIvCSv8HmwTNhYFY6B7_9afsTKgGeLHqurV7Zx3A40ITaxFcCgxCZz-RggIU21JuGkSh_3UIfvezkEXgkJPoHE9XBjqRjVyNdGNMdVxm4Cay7f1xEvEBTYy9v_qy0p4fOm3Ggv84NsvzGXZmL0OnDRr64PhEUHcUsSlpXV10y8qWn-WnZZKJOaCaTI6cpdFr4TmSU_ohnW2DRob4YBzJf3AuHTiaBcJsOBihJaMEAKbVLt47RuK5QJW2tB3KKEb5b0Hw4LLJdGPCCYjBczMwdoAZwvYvbxGFGIzAhGvmTTL53uPVOeipbZaMgLmQmRT3gUjK_EyrLq7F2IZKq-x6ssXFCM_i2vcHSjHLA5R-SJiexUN0zTjHxM7YnrPSCUKFIvlkBylgbQdDoR0O1K63MvGwuIPNu32G_Yryt3Ns1jCytbQnRC9GKXlTaY4QRUczUkOWsI49s-_6ygxRcp66NAkUbS8jsfgT5vZRXHvR20M_ZcQlmIE7K6y-HJHYjP0LX0z7aKclg-LkZ3-xEX82kO16NRR555IfEhlRJABJ7PZd32oOOoHwYfJu6rAIOkNRSn0wIlXwDh4SVL26ZLcx8w9JER8sGbnotHuJTvDsUaWzBlGYxm35S0DJprvXO2zI=w994-h491-no)
#2. Make your edits. When ready to save changes, create a new branch for the commit (StudentLastName_AcceptanceCriteria). This branch name is what the project manager will see when you send a pull/review request.

![branch 3](https://lh3.googleusercontent.com/I0pNtMB5DWSrWJhkp0g_FjYG3YqjzG0FRP2Su5dD4S89Xa7adCmk_jGzlieVtHquO34We45c_5ngjjp6HkBUFOEY3tzpx0KV8HLDEkdkSptSuD6xDxWDl43l7wZHUXxz-qpOP5Zg3o1xzXmOodFKDMXkjaKNkj-ifxfF_QsjB-gRmGujlCbjbNG_F9mTS7lrsKiALG3rQBxc0Ey2vdoF0wNPGZhBfEellJrwD-cffSTXlHzHxhP-f438r7Otu-hPEitOLSFO6TTibbULjMPG2RuZBmqi5Uql-3upa9pJc19yYRHp6doT6gCwkjq_9Bf_z77BX47_xu5zKjuAmagnMogVKsFEIMyq5XRGjDzTUROGFpek3hqcZr9U0aZw4vKi7FekcBXOnNOqlWb0kdGEaEjUMZqz_7D_IY8y6mU_WjDqTd-QEqHj5H_KfX6knPnOLn9k9rixRIE__ZqHDR9U6cPHQwaci3Wh8FcwRxt6xL8mIyflPBV3NdB2qD671BsKhN4NVAkMA8J0W18ytKFehx8tugPcxCIfunVcXu7V7H738OJ7oH6ZCL0AnppR7LrgK0iHLVIszcSTdDJBETQkRTCJxyjopgj1mrNai7dlybeZyvWnsod7nH1DGeupxFxXIVpAS5JePQeNAK6ZCG2gIzBwxVkB75A=w984-h362-no)
#3. Under the pull requests tab, we will be creating a new one. The most recent changes will be listed at the top. We will go ahead and choose the newly created branch we saved edits to. Confirm the name is the same as what you created in step 1. 

![branch 4](https://lh3.googleusercontent.com/piJqcQWL4ggEAa24mh3lS3FKSBgra6g_Ei0CsJ4nYFoUkKAXLzL6_PkUYXkdnEX57TrgsqDo_4GLaCYNQ7SsDYF8sRRvYSZtnIO705_13wUIcmY9EvGP9dfCzFsm2ISMiVnLt7d5_VBrh8YERdA_HTgEFxpyK_Ir2J-ZB32sZTngyiYZUsoUtuHgI6Njldggk6QyzwE5zcUUo15RhbgWV5qyvY3ZA39z_edMHU5eEgrA8uBfnx7IQzqU9iXTtqyK8w3jRx7SNtkNuAkh1_9dvEC-l0conSnzlY3vft0qbQD2hb8oJlvsrfAFIEWkJMipszpACf1KOqKzWBOuI1WX-7n6HOG5Q-SHrguxnpmwuTDh-ew0vZSOlVoSsCJjMkJQ7I6jNNL3A-L2RrTwMGxdhF5iR2G2OfLg5vyyrFjMin2fcjhvHxo7DAS3qx7NMZodtVaQ6yLQdjTtFBwoj_KiGLiVAHkMWtigJCGxvDjWp3oxMSXwi7f7YS7OfE_CJhzIUijbdhwkH0QV8H4y3yfp3V4vGsvoiJPCPx2tV5_U0w8fF7xkmta6k0gCDxWIMbppapmPzEc06wlaQm7OBvba0lJXppB1CdYhyMHUVBTWAKN9lhDQWROy3mQ2PYSeqjArjijBdAIGZcYVbO4cyQ8X29BSd0EMMuM=w967-h618-no)
#4. Enter a decription of the changes you made. And confirm the pull request by selecting "create pull request". At the top of the page, the branches to be compared will be shown. The master branch should be in the left tile, and the right tile shows that we are comparing (that master branch) to the edits we made in our branch from step 1.

Now you've made edits, saved them in a new branch, and opened a pull request so that the product manager can review and merge as needed. 