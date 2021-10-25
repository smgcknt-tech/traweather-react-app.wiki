# branches 
|branch|role|
|--------|------|
|main |same code as deployed app|
|hot fix|emergency bug fixes found in deployed app (deletable)|
|release |final confirmation before deploy|
|develop |you can develop here |
|feature |branches separated by issue  (deletable) |


# principle  
* Do not edit the main branch directly.  
* Changes in the feature branch should not be merged directly into anything other than develop  
* Create a feature branch from the develop branch and work there.  
* Use "rebase" when merging hotfix changes into the main branch

# caution  
* do not forget to merge changes of release branch into develop too.  
* Merge changes from all feature branches into develop before creating the release branch  
* Don't forget to merge into the develop branch if there are any changes in the hot fix branch  

    
  
  
  
  
  
![](https://nvie.com/img/git-model@2x.png)
