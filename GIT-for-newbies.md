 Rosie Fisher. 24 Feb 2016. 

Ben A just explained to me the process for basic use of GIT for modification of the NGEE-T model code. I was going to write these notes up for myself but figured they might be of more use here.  This (partially) assumes that you already know how to navigate around CESM/ACME on svn.

1. **Log in to github.com** (in browser, not terminal).  I am already added to the NGEET repository, but if you aren't then that needs to happen first. 

2. Go to https://github.com/NGEET/ed-clm. This is the **REFERENCE REPOSITORY.** 

3. **Fork the repository** using the 'fork' button in the top right. This will create your own mirror/sandbox of the reference repository, for you to do with what you please. 

4. **Go to a terminal.** Ideally one on which you are already set up to run CESM/ACME, such that the code will work and all of the needed libraries will be there.  

5. **Clone the repository** onto your server. The command I used was : _git clone git@github.com:rosiealice/ed-clm.git ed-clm-0_
In this, the link was generated from the 'code' tab on the git browser of my local sandbox. There is a tab which says "HTTPS". The dropdown menu can change this to 'SSH'. I had to add my ssh key to github (found in .ssh/is_rsa.pub on yellowstone) and use SSH to make this work (in settings/ssh). This is probably a user specific issue. Ask for help if you get stuck. 

6. Now you have a version of the code on your machine. It should look like CESM/ACME and have 'cime' and 'components' directories, among other things. 

7. **Make yourself a branch** on which to change things you might care about. For example. _git checkout -b rosie/newbranchname_ would make that happen. 'rosie' is a coding convention so that we know whose branch it is (obv. you should add your own name there). Look at your new branch, and all the others, with _git status_
Use _git branch -v -a_ to look at the list of all available branches. 

8. **Edit code** Change stuff in the branch.  Start with something small and easy as a proof of concept. Ideally test it. 

9. **Look at what you did**. Use _git diff_

10. **'Stage' your changes**. This has no analogue in svn. These are changes you will commit to the branch, the need to be put in this staging area one file at a time, before that can happen. Like a big 'are you sure?' button.  This works using _git add components/clm/src/dir/file.F90_ where dir/file are the directory and filename you modified.  

11. **Look at what you did**. Use _git diff --staged_ to see code mods or _git status_ to see the files you changed and staged. 

12. **Commit changes to local branch**. Use _git commit_ to make a new revision to your local branch. 

13.  **Look at what you did**. Use _git log_ to show what you did. _git log -1_ (or 2,3) shows the last 1,2,3, commits. 

14. **Push your local branch into your github repository**.  Use _git push origin rosie/newbranchname_ where 'origin' directs it to _your_ repository, not the main one, and of course, rosie/newbranchname should be changed to the appropriate path. 

15. **Check for updates from the reference repository**. First, add a remote link to the reference repository _git remote add NGEET-main git@github.com:NGEET/ed-clm.git_ .

Next, (if your branch isn't in the reference repo (which it won't be, yet)) change to your local 'master' branch: _git checkout master_. 

Then, checkout the code from the ref. repo. into your local master _git pull NGEET_main master_ 

Move to your branch, e.g.  _git checkout rosie/newbranchname_

Merge the local master code into your local branch. _git merge master_