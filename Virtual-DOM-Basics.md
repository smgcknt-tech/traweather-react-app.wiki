# What is DOM ?
* DOM means Document Object Model. It is hierarchical representation of web page such as HTML. DOM model is constructed as a tree of object

![Screen Shot 2021-12-16 at 15 39 28](https://user-images.githubusercontent.com/54715182/146321106-52abfd4e-5a68-479b-8590-e93b2dacfb4e.png)

# Why Virtual DOM is invented
* DOM manipulation is very slower. For example. A user modifies a content then the whole DOM of the page needs to be re-rendered because of that one little change. This change is very expensive in terms of time complexity.

# What is Virtual DOM ?
* a copy of the original DOM kept in the memory and synced with the real DOM by libraries such as ReactDOM. This process is called Reconciliation.
* Virtual DOM has the same properties that of the Real DOM, but it lacks the power to directly change the content of the screen.

# How Virtual DOM works ?
* when there is a update in the virtual DOM, react compares the virtual DOM with a snapshot of the virtual DOM taken right before the update of the virtual DOM. 

### Diffing 
With the help of this comparison React figures out which components in the UI needs to be updated. This process is called diffing. 
### Diffing Algorithm
The algorithm that is used for the diffing process is called as the diffing algorithm.

* Once React knows which components has been updated, then it replaces the original DOM nodes with the updated DOM node.

### Make sure to use key when changing one of sibling element
* Without key, ReasctDom change all sibling element

