# Commit Protocol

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

# Pull requests

Pull requests should be for a single atomic set of changes. Mixing multiple unrelated changes together makes it hard to review code, and hard to debug when something unexpected happens. The more code that is changed at once and the more unrelated things that are changed, the more likely we are to make mistakes and introduce bugs.

## Code cleanup
Prior to submitting a pull request, please review your changes and ensure:

1. All debug output should be removed or placed into a logical block that limits when it is written, e.g. `if (fates_global_verbose())` or `if (DEBUG)`, and disabled by default. Do *not* simply comment out debug statements.

1. All debug output must be directed to the fates log file, i.e. `write(fates_log(), *)`. Pull requests that use standard out or the host log, e.g. `write(*, *) or write(iulog, *)` will not be accepted.

1. The Fortran standard specifies a maximum line length of 132 characters. Most compilers, i.e. intel, gnu, pgi, allow this requirement to be ignored. The NAG compiler enforces this and it can not be turned off. Since we are required to support NAG, we must continue lines that extend past 132 characters. It's also just bad practice to have such long lines because they are hard to read. Both vim and emacs can be configured to show column numbers.

## Test your changes

1. If your changes are runtime configurable, you should add a new test that exercises the non-default state. See [adding tests](https://github.com/NGEET/ed-clm/wiki/Testing-Protocols).

1. Follow the [testing protocols](https://github.com/NGEET/ed-clm/wiki/Testing-Protocols) for scientists.

1. It is expected that all test functionality will always pass. This includes bit for bit restart and threading. Baseline tests for ed/fates may or may not be bit for bit depending on the nature of your changes. Include a list of *failing* test results in the pull request, along with an explanation of why they are failing. Do **not** include passing results.