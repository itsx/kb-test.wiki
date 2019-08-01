
# Github guidelines

Here are guidelines for working with Github in Trigema. They describe general rules and high level settings. All are mandatory.  

1) [General rules](#general-rules)  
2) [Repository settings on Github](#repository-settings-on-github)  
3) [Branch management](#branch-management)  
4) [Branch naming scheme](#branch-naming-scheme)  
5) [Local developement and testing environment](#local-environment-for-developement-and-testing)  
6) [Workflow](#workflow) 
7) [Commits](#commits)  
8) [Gitignore](#gitignore-files)

## General rules
* each deployable project should be included into it's own repository
* each master branch should be always deployable to a production server. It means it should be always prepared for use by customers.  
* all texts on Github have to be in English (code, comments in code, descriptions of commits, names of branches, names of repositories, discussions in code-review, materials in knowledge base etc.)    
* text files should be encoded in UTF8  
* TODO specify the rule about the tabs versus spaces  


## Repository settings on Github  
All repositories for developement have to have these Github settings to protect them from deletion and to assure our workflow.
  
In Repository->__Branches__ settings:  
  
All __stable branches__ (master) have to have these settings on Github:  
* Setted as __protected__.
* Require pull request reviews before merging (Required approving reviews: 1)
* Restrict who can dismiss pull request reviews - Organisation and repository administrators
* Require status checks to pass before merging
* Require branches to be up to date before merging  
* Include administrators
* Restrict who can push to this branch - Organisation and repository administrators + assigned Gatekeeper

In Repository->__Options__ settings:  
* Merge button - _*Allow merge commits*_ (only this variant is allowed). _Allow squash commits_, _Allow rebase_ can be used only in feature branches  

Repositories of non-developement nature, for example knowledge base (/trigema/kb) , have to have it's master branch set as protected. Other restriction and settings depends on consideration.     
   
[Detailed howto for repository settings](../howtos/github/repo-settings-github.md)  

## Branch management  
__Stable branches__  
   
There is only one __*stable*__ branch called __*master*__. It won't be deleted at any time. Access to this branch is restricted to Adminstrators or assigned __*gatekeepers*__. Gatekeeper is a person responsible for pushing new changes to this branch via Pull requests.  
   
__Feature branches__   

All developement is done in __*feature branches*__. They are branched off the master branch and live only until the developement is merged back to the master. After the merge, they are deleted.   
  
## Branch naming scheme  
Decriptive part of the name should be short (to 30 chars) but it should be as descriptive to make other contributers to know roughly, what is in this branch.   

__Regular branch pattern:__  
`[descriptive-feature-name]`

__Example:__  
`seznam-crawler-speed-improvement`    

__Bugfix branch pattern:__    
`fix-[descriptive-bug-name]-[bug code]`
 
bug code: issue id on a github (or ID from other bug tracking system)  

__Example:__  
`fix-sreality-crawler-ISS017` 
  
## Local environment for developement and testing   
Neccessary steps for successfull setting up of the local developement environment should be decribed in README.md.
Also steps for successfull testing should be described in README.md.   

## Workflow  
We have only one very simple workflow at the moment. This involves only one stable branch (__master__). All commits have to be done into some feature branch and merged to the master via Pull Request. This protects the master branch from errors and sets quality control checks before and also after the merge.  
  

**_Workflow for developement_**   
1) __*Clone repository*__ from github to your local machine  
2) __*Create new feature branch*__ from the master branch and __*push new branch*__ to the github.  
3) __*Contribute*__: make commits with developement to this branch (create commits according to [Commits](#commits) guidelines)  
4) __*Create a CodeReview via Pull Request*__: when code review is desirable, create new Pull request and __*specify reviewers*__ which are demanded for this review. Code review should be started as soon as is something for review to keep reviewes in touch with the project.    
5) __*Update feature branch*__: update feature branch daily with master branch. 
6) __*Create a Pull Request for merge*__: when the developement is finished, create Pull request for merging into a master branch.
7) __*Fix Code Review*__: fix all requested changes from CodeReview 
8) __*Check status of your branch*__:check status of your branch on a test machine.  
9) __*Gatekeeper merges the branch*__: tell __*gatekeeper*__ to push changes to a master branch  
10) __*Check the status master branch after merge*__: check deployed master branch on a test machine.  
11) __*Delete merged feature branch*__: after merge is finished, delete merged feature branch, if you don't need it.  
 
Besides daily updates of feature branch and different deploying, workflow is the same as Github workflow depicted here:  
[See GitHub branch flow](https://guides.github.com/introduction/flow/)  


## Commits

For committing into all project repositories, following guides are mandatory:  
* every commit has to have it's author corresponding to some GitHub account.  
* every commit has to have it's __description__ .This description can be short but for nontrivial commits have to be descriptive (e.g.: added new class cparse for parsing , minor changes in cparse class).
* every commit should contain __isolated__ feature, fix, improvement etc. or changes in one of those.
* after commit, branch should be __buildable__ and should __pass all the tests__.
   
## Gitignore files
  
We want to have clean repository containing only neccessary files. For that reason, it is mandatory to use gitignore files.  
  
Each repository has to have it's __*.gitignore*__ file in it's root directory containing project specific patterns.  
  
Everybody who commits to Trigema repositories has to have also it's own global gitignore file: __*~/.gitignore_global*__ in his home directory, which specifies OS and text-editor specific patterns. Global gitignore have to be also added to git config: [Global gitignore - GitHub help](https://help.github.com/articles/ignoring-files/#create-a-global-gitignore)       

Maintained .gitignore files for specific languages and frameworks can be found here: [github.com/github/gitgnored](https://github.com/github/gitignore)  
There are also the global .gitignore files under the /Global directory.
  
When creating new repository or when configuring git on a local machine, create your own .gitignore files with use of the files under the link above, just combine files which are related to your project or local machine OS and text-editor.  

If you use only linux + vim, here is prepared global gitignore file: [combined linux + vim global gitignore](./.gitignore_linux_vim_global)  

