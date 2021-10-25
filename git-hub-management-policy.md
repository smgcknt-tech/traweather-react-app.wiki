# branches 
|branch|role|
|--------|------|
|main |same code as deployed app|
|hot fix|emergency bug fixes found in deployed app||
|release |final confirmation before deploy|
|develop |you can develop here |
|feature |branches separated by issue |


# principle  
* Do not edit the main branch directly.  
* Changes in the feature branch should not be merged directly into anything other than develop  
* Create a feature branch from the develop branch and work there.  
* Use 'rebase' when merging hotfix changes into the main branch
* Before merging changes from the develop branch into the main branch, create a release branch folder and use a version number for each branch's name.  

# caution  
* do not forget to merge changes of release branch into develop too.  

    
  
  
  
  
  
![](https://nvie.com/img/git-model@2x.png)
