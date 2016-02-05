We follow the commit protocol imposed by the CIME development team.  See: 

[https://github.com/CESM-Development/cime/wiki/CIME-Git-Workflow](https://github.com/CESM-Development/cime/wiki/CIME-Git-Workflow)


### Commit Template

Commits **MUST** use the following template (that we stole from CIME):

    [ 50 character, one line summary ]
    
    [ Description of the changes in this commit. It should be enough
      information for someone not following this development to understand. 
      Lines should be wrapped at about 72 characters. ]
    
    Fixes: [NGT-ED Github issue #]
    
    User interface changes?: [Yes (describe what changes), No]

    Code review: [Names]
    
    Test suite: [suite name, machine, compilers]
    Test baseline:
    Test namelist changes:
    Test answer changes: [bit for bit, roundoff, climate changing]
    Test summary:



### Configure Automatic Use of the Template

You can configure git to use this template automatically.  First, save the above text to a template on the machine where you commit: `~/.cime-commit-template.txt`

Option 1: Issue the following onetime setup for all repos you use on this machine.  

* `git config --global commit.template $HOME/.cime-commit-template.txt`


Option 2: If you want to use this template with only one project (ie NGT-ED)

* `cd /path/to/sandbox`

* `git config commit.template $HOME/.cime-commit-template.txt`



### Configure a Default Editor

`git config --global core.editor [editor of your choice: emacs, vi, vim, etc]`

