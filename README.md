# General Instructions for CSC322 Homework Assignments

1. Once a student has been invited and accepted the invitation to the "UM-CSC322-Spring2027" GitHub organization, they have to create their own private repository within that organization.
   1. [Navigate here](https://github.com/orgs/UM-CSC322-Spring2027/repositories) and click "New Repository"
   2. Make sure the owner is "UM-CSC322-Spring2027" and name it `CSC322-Spring2027-<caneid>` (replacing &lt;caneid&gt; with your actual Cane ID, e.g., jxs3147).
2. In your Linux or macOS environment, install the "gh" package for the GitHub command line tools.
   1. In Linux, you can do so as follows: `sudo apt install gh`
   2. In macOS, you can install [Homebrew](https://brew.sh/) and then install the "gh" package: `brew install gh`
3. In your Linux/macOS environment, perform the following commands (only needs to be done one time):
   1. `gh auth login` (this authenticates you once)
   2. `git clone https://github.com/UM-CSC322-Spring2027/CSC322-Spring2027-<caneid>` (this clones your new repository to your local environment -- ignore any warnings about it being empty)
   3. `cd CSC322-Spring2027-<caneid>` (change into the new directory that was created).
   4. `git remote add upstream https://github.com/UM-CSC322-Spring2027/CSC322-Assignments.git` (this links your private repository to our homework repository)
4. Every time new homework is released, you need to pull it into your repository as follows:
   1. `git pull upstream main` and then `git push origin`
   2. Now you can see any new homework folders, such as "hw1", "hw2" etc.
   3. Navigate into the new folder and read the README.md file that is contained therein. These are the homework instructions.
   4. Create new files as per the homework instructions inside the same folder (i.e. inside "hw1" or "hw2" etc.)
5. When you are done with the homework, be sure to add the files to your repository, commit and push them:
   1. `git add -A` (adds any new files)
   2. `git commit` (commits any changes and asks you for a quick sentence on what the changes were, i.e. "new homework files", or "I made another change to my homework to fix a loop issue" or something like that)
   3. `git push` (this pushes any changes upwards to the repository -- at this point the teacher and TAs can see your homework.
   4. If you make any further changes before the deadline, be sure to repeat the last three steps.
