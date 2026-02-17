PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git init
Reinitialized existing Git repository in C:/Users/agaza/OneDrive/Desktop/git урок 1/.git/
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> cd .git
PS C:\Users\agaza\OneDrive\Desktop\git урок 1\.git> dir


    Directory: C:\Users\agaza\OneDrive\Desktop\git урок 1\.git


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----         2/14/2026  12:33 PM                hooks
d-----         2/14/2026  12:33 PM                info
d-----         2/14/2026  12:33 PM                logs
d-----         2/17/2026   6:49 PM                objects
d-----         2/14/2026  12:33 PM                refs
-a----         2/14/2026  12:33 PM             14 COMMIT_EDITMSG  
-a----         2/17/2026   6:49 PM            130 config
-a----         2/14/2026  12:33 PM             73 description      
-a----         2/14/2026  12:33 PM             23 HEAD
-a----         2/14/2026  12:33 PM            145 index


PS C:\Users\agaza\OneDrive\Desktop\git урок 1\.git> cd ..
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git add index.html  
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git add .
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git commit -m 'start my prokect'
On branch master
nothing to commit, working tree clean
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git status
On branch master
nothing to commit, working tree clean
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git commit -m 'start my prokect'
On branch master
Untracked files:
  (use "git add <file>..." to include in what will be committed)   
        .gitignore

nothing added to commit but untracked files present (use "git add" to track)
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git status
On branch master
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)    
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)   
        node/

no changes added to commit (use "git add" and/or "git commit -a")  
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git branch
* master
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git branch -D newBranch
error: branch 'newBranch' not found
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git branch
* master
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git checkout newBranch
error: pathspec 'newBranch' did not match any file(s) known to git
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git checkout master
D       index.html
Already on 'master'
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git status
On branch master
Changes not staged for commit:
  (use "git add/rm <file>..." to update what will be committed)    
  (use "git restore <file>..." to discard changes in working directory)
        deleted:    index.html

Untracked files:
  (use "git add <file>..." to include in what will be committed)   
        node/

no changes added to commit (use "git add" and/or "git commit -a")  
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git add .
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git add .
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git commit 'created style.css'
error: pathspec 'created style.css' did not match any file(s) known to git
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git checkout master
A       .gitignore
A       style.css
Already on 'master'
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git check out master

git: 'check' is not a git command. See 'git --help'.

The most similar command is
        checkout
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git bracnh]
git: 'bracnh]' is not a git command. See 'git --help'.

The most similar command is
        branch
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> \git branch
\git : The term '\git' is not recognized as the name of a cmdlet, 
function, script file, or operable program. Check the spelling of  
the name, or if a path was included, verify that the path is       
correct and try again.
At line:1 char:1
+ \git branch
+ ~~~~
    + CategoryInfo          : ObjectNotFound: (\git:String) [], C  
   ommandNotFoundException
    + FullyQualifiedErrorId : CommandNotFoundException

PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git branch
* master
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git merge\
git: 'merge\' is not a git command. See 'git --help'.

The most similar command is
        merge
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git merge
fatal: No remote for the current branch.
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git  merge neBranch
merge: neBranch - not something we can merge
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git  merge newBranch

merge: newBranch - not something we can merge
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git config --global user.name
Togrul
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git branch -M main
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git remote add origin https://github.com/Togrul-A/GitCourse.git
PS C:\Users\agaza\OneDrive\Desktop\git урок 1> git push -u origin main
fatal: User cancelled dialog.
Enumerating objects: 3, done.
Counting objects: 100% (3/3), done.
Writing objects: 100% (3/3), 217 bytes | 217.00 KiB/s, done.       
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)      
To https://github.com/Togrul-A/GitCourse.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.
PS C:\Users\agaza\OneDrive\Desktop\git урок 1>\
