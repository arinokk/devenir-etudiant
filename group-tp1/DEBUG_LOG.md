## Arina Buniatyan

### From Session 5

#### 1. git status says "not a git repository"

-   **What happened: I expected to see the status of my repository, instead I got fatal: not a git repository (or any of the parent directories): .git**
-   **My guess:I accidentally stepped out of the repository directory after running cd ...**
-   **How I checked:I ran pwd and saw I was in the home directory instead of bughunt**
-   **The fix:cd bughunt**
-   **Did it work?:Yes. git status showed the current branch and untracked files.**

#### 2. cat: tolmaa.txt: No such file or directory

-   **What happened:I wanted to read the contents of tolma.txt, but the terminal returned cat: tolmaa.txt: No such file or directory.**
-   **My guess:I made a typo in the filename (added an extra a).**
-   **How I checked:I checked the exact spelling of the command (or ran ls) and saw the file is named tolma.txt.**
-   **The fix:cat tolma.txt**
-   **Did it work?: Yes. It printed Tolma: grape leaves, rice, meat**

#### 3. git commit says "nothing added to commit" and Add: command not found

-   **What happened:lavash.txt, I ran git commit -m "Add lavash", which said nothing added to commit but untracked files present. Then I tried typing Add lavash.txt and got bash: Add: command not found.**
-   **My guess:First, I forgot to stage the new file before committing. Second, I missed the git prefix and capitalized Add when trying to stage it.**
-   **How I checked:I read the Git output hint (use "git add <file>...") and noticed the missing git keyword in my next command.**
-   **The fix:git add lavash.txt followed by git commit -m "Add lavash"**
-   **Did it work?:Yes. Git staged lavash.txt and created the commit **

#### 4. git switch desert says "invalid reference: desert"

-   **What happened:I tried to switch to a branch named desert, and Git returned fatal: invalid reference: desert.**
-   **My guess:The desert branch does not exist yet, so I cannot just switch to it without creating it first.**
-   **How I checked:I realized I hadn't created the branch before (or checked existing branches with git branch).**
-   **The fix:git switch -c desert**
-   **Did it work?: Yes. Git created the new branch and output Switched to a new branch 'desert'.**

#### 5. NameError: name 'totl' is not defined

-   **What happened:On line 3, I expected the program to calculate and print the average grade, but instead I got NameError: name 'totl' is not defined.**
-   **My guess:I made a typo in the variable name when calling it in print().**
-   **How I checked:I compared line 2 (total = sum(grades)) with line 3 (totl / len(grades)) and read Python's hint: Did you mean: 'total'?.**
-   **The fix:Change totl to total on line 3: print("Average:", total / len(grades))**
-   **Did it work?: Yes. It calculated and printed Average: 15.0.**

#### 6. Unexpected output Total: 500500500 instead of 1500

-   **What happened:he code ran without errors, but printed Total: 500500500 instead of Total: 1500.**
-   **My guess:price was defined as a string ("500"), so multiplying by 3 repeated the string three times instead of doing math.**
-   **How I checked:I looked at line 1 (price = "500") and noticed the quotation marks around the number.**
-   **The fix:Remove the quotes on line 1 (price = 500) or convert it using int(price) * 3.**
-   **Did it work?: Yes. It performed numeric multiplication and printed Total: 1500.**

#### 7. FileNotFoundError: No such file or directory: 'recipe.txt'

-   **What happened:On line 1, Python threw FileNotFoundError: [Errno 2] No such file or directory: 'recipe.txt'**
-   **My guess:The filename in the code is missing an s or doesn't match the actual file in the folder.**
-   **How I checked:I checked the files in the directory and saw recipes.txt and read.py, not recipe.txt.**
-   **The fix:Change "recipe.txt" to "recipes.txt" on line 1: with open("recipes.txt") as f:**
-   **Did it work?: Yes. Python found and opened recipes.txt and printed its contents.**

#### 8. IndexError: list index out of range

-   **What happened:On line 2, trying to print days[3] gave IndexError: list index out of range.**
-   **My guess:Python indexing starts at 0, so a 3-item list only has indices 0, 1, and 2.**
-   **How I checked:I counted the elements in days = ["Mon", "Tue", "Wed"] (0: "Mon", 1: "Tue", 2: "Wed") and realized index 3 doesn't exist.**
-   **The fix:Use index 2 to get the third element (print(days[2])), or use days[-1] for the last element.**
-   **Did it work?: es. It printed Wed without errors.**


### From my own work

####  Accidental commit on the wrong branch in Git

-   **When and where: Working on a local repository in Git Bash on my laptop.**
-   **What happened:I ran git commit and realized the changes were saved to the master branch instead of my feature branch.**
-   **My guess:I forgot to switch to my working branch before making the commit.**
-   **How I checked:I ran git status and git log -n 2 and saw the latest commit sitting on master.**
-   **The fix:Created/switched to the right branch (git switch -c new-branch) and reset the commit on master (git switch master and git reset --soft HEAD~1).**
-   **Did it work?:Yes. The commit stayed safely on the new branch while master stayed clean.**