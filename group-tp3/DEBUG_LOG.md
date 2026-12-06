Lilit, [6 дек. 2026 г., 19:50:56]:
Lilit Bektashyan
From Session 5
1. git commit fails with "Author identity unknown"
What happened: I tried to commit my changes using git commit -m "update", and Git rejected it with Author identity unknown.
My guess: Git does not know my name and email address on this computer yet.
How I checked: I ran git config --list and saw that user.name and user.email were missing.
The fix: I set my identity using git config --global user.name "Lilit Bektashyan" and git config --global user.email "lilit@example.com".
Did it work? Yes, git commit created the commit normally.
2. git push rejected with "no upstream branch"
What happened: After creating a new branch and committing, I ran git push and got fatal: The current branch has no upstream branch.
My guess: The remote repository on GitHub does not have a matching branch connected to my local branch yet.
How I checked: I ran git branch -vv and saw there was no remote tracking branch linked.
The fix: I pushed using git push -u origin lilit-debug-log.
Did it work? Yes, the branch was pushed to GitHub and linked for future pushes.
3. git checkout blocked by uncommitted local changes
What happened: When trying to switch branches with git checkout main, Git aborted with error: Your local changes to the following files would be overwritten by checkout.
My guess: I edited a tracked file on my current branch and did not commit or stash it before switching.
How I checked: I ran git status and saw modified files listed in red under "Changes not staged for commit".
The fix: I saved my work with git add . and git commit -m "save progress" before switching branches.
Did it work? Yes, git checkout main switched branches cleanly.
4. git pull fails due to a merge conflict
What happened: Running git pull stopped with CONFLICT (content): Merge conflict in index.html and Automatic merge failed.
My guess: Both the remote branch and my local branch modified the same lines in index.html.
How I checked: I opened index.html and saw <<<<<<< HEAD, =======, and >>>>>>> conflict markers.
The fix: I removed the markers, kept the correct code, then ran git add index.html and git commit -m "resolve merge conflict".
Did it work? Yes, the merge completed and git status showed a clean working tree.
5. Python IndentationError: expected an indented block
What happened: Running my Python script crashed immediately with IndentationError: expected an indented block on the line after an if statement.
My guess: The code inside the if block was not indented with spaces.
How I checked: I looked at the line number shown in the traceback and saw the print() statement started at column 0.
The fix: I indented the line inside the if block using 4 spaces.
Did it work? Yes, the script ran without syntax errors.
6. Python NameError: name '...' is not defined
What happened: My script stopped with NameError: name 'totl' is not defined.
My guess: I misspelled the variable name total when printing it.
How I checked: I compared the variable definition total = 10 at the top with print(totl) at the bottom.
The fix: I corrected the typo from totl to total.
Did it work? Yes, Python printed the value 10 as expected.
7. Python TypeError: can only concatenate str (not "int") to str
What happened: Trying to print "Age: " + age raised TypeError: can only concatenate str (not "int") to str.
My guess: age is an integer, and Python cannot join a string and an integer using + directly.
How I checked: I checked type(age) and confirmed it was <class 'int'>.
The fix: I converted age to a string using "Age: " + str(age) (or an f-string f"Age: {age}").
Did it work? Yes, it printed Age: 20 without any error.
8. Python FileNotFoundError: [Errno 2] No such file or directory
What happened: Opening a data file with open("data.txt") raised FileNotFoundError: [Errno 2] No such file or directory: 'data.txt'.
My guess: Either the file name was slightly different or I was running Python from the wrong directory.
How I checked: I ran ls in the terminal and saw the file was actually named data.csv inside a subfolder.



The fix: I updated the path in open("folder/data.csv") to match the exact file name and location.
Did it work? Yes, Python opened and read the file successfully.
From my own work
git clone fails with Permission denied (publickey)
When and where: Cloning the assignment repository at home on my MacBook Air
What happened: When I ran git clone git@github.com:iamdianaaa/devenir-etudiant.git, Git failed with git@github.com: Permission denied (publickey). fatal: Could not read from remote repository.
My guess: My computer did not have an SSH key configured and added to my GitHub account yet.
How I checked: I checked ~/.ssh and my GitHub SSH keys settings page and saw no active key registered.
The fix: I generated a new key with ssh-keygen -t ed25519, copied the public key using pbcopy < ~/.ssh/id_ed25519.pub, added it to GitHub Settings, and verified with ssh -T git@github.com.
Did it work? Yes, GitHub authenticated my account (Hi LilitBektashyan!) and git clone downloaded the repository.
