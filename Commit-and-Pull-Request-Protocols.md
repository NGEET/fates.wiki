We follow the commit protocol imposed by the CIME development team.  See: 

[https://github.com/CESM-Development/cime/wiki/CIME-Git-Workflow](https://github.com/CESM-Development/cime/wiki/CIME-Git-Workflow)


Commits **MUST** use the following template (that we stole from CIME):


`[ 50 character, one line summary ]`
``
`[ Description of the changes in this commit. It should be enough
information for someone not following this development to understand. 
Lines should be wrapped at about 72 characters. ]`
``
`Test suite: `
`Test baseline: `
`Test namelist changes: `
`Test status: [bit for bit, roundoff, climate changing]`
``
`Fixes: [NGT-ED Github issue #]`
``
`User interface changes?: [Yes (describe what changes), No]`
``
`Code review: [Names]`



You can configure git to use this template automatically:


`# save the template to ~/.cime-commit-template.txt

# onetime setup for all repos you use on this machine
git config --global commit.template $HOME/.cime-commit-template.txt

# per sandbox setup if you have different templates for different projects
cd /path/to/sandbox
git config commit.template $HOME/.cime-commit-template.txt

# configure the default editor
git config --global core.editor [editor of your choice: emacs, vi, vim, etc]`
