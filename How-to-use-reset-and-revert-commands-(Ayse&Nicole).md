You can use `reset` or `revert` for undoing commits.

### Reset
`reset` reverts changes by moving a branch reference backwards in time to an older commit. 
`reset` works for the local repository, it won't affect the remote repository. 

Ex1: `git reset HEAD~1` // will go up 1 commit from where HEAD is.

(HEAD always points to the most recent commit which is reflected in the working tree. Most git commands which make changes to the working tree will start by changing HEAD.
The tilde operator (~) takes in a trailing number that specifies the number of parents you would like to ascend.)

You can see the effects for the `reset` command in the image below.
![](https://github.com/aysebilgegunduz/SimpleChatServer/blob/master/imagesForWiki/reset4.png)

### Revert

To affect the remote repository also, we should use `revert`. In order to reverse changes and share those reversed changes with others, we need to use `git revert`.

Ex: `git revert HEAD` // the `revert` command will create a new node from where HEAD is.

You can see the effects for the `revert` command in the image below.
![](https://github.com/aysebilgegunduz/SimpleChatServer/blob/master/imagesForWiki/revert1.png)

The difference between `revert` and `reset` is `reset` will delete your old commit but revert will create a fresh node and undo the changes from your old commit.