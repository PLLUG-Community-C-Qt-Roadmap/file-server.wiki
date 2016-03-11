## Git: Using Git

### Git.1: Create separate feature/fix branch for each task.
Make only necessary changes to implement some feature or make bugfix, and keep them in separate branch. That will allow to simplify code review and keep track of all changes.

***

### Git.2: Name of feature branch should be informative and contain task ID.
Create a name that allow everyone to easily recognize what kind of changes it contains. Task ID will allow to keep connection to certain ticket. Also feature- and fix- prefixes for branches that contain feature implementation or bugfix could be a good practice.

**Examples (Good):**

`feature-21-CommandLinedParser`

**Examples (Bad):**

`version-1 `

***

### Git.3: Commit comment should be informative and clearly describe waht was changed.
You should be able to look at commit description and understand changes in general without looking into diff. 

**Examples (Good):**

`.gitignore updated to exclude files generated for C++ project`

**Examples (Bad):**

` small fixes `

For more bad examples look here: http://whatthecommit.com/ (F5 for new one)
***


