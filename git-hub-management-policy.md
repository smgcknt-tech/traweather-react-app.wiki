# branches 
|branch|role|
|--------|------|
|main |same code as deployed app|
|Hotfix|emergency bug fixes found in deployed app (deletable)|
|Release |final check or test before deploy. use Ver# for branch name|
|develop |working branch to change code |
|Feature |branches separated by issue  (deletable) |


# principle  
* Do not edit the main branch directly.  
* Changes in the feature branch should not be merged directly into anything other than develop  

# caution  
* Do not forget to merge changes of release branch into develop too.  
* Merge changes from all feature branches into develop before creating the release branch  
* Don't forget to merge into the develop branch if there are any changes in the hot fix branch  
* Use "rebase" when merging hotfix changes into the main branch



# prefix for commit message
|prefix|role|
|--------|------|
|feat:|A new feature|
|fix: |A bug fix|
|docs:|Documentation only changes |
|style:|Changes that do not affect the meaning of the code (white-space, formatting, missing semi-colons, etc)|
|refactor:|A code change that neither fixes a bug nor adds a feature|
|perf:|A code change that improves performance|
|test:|Adding missing or correcting existing tests|
|chore: |Changes to the build process or auxiliary tools and libraries such as documentation generation

  
  
![](https://nvie.com/img/git-model@2x.png)
