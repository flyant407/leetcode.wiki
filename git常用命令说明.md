## 回退
- 仅仅是改变`HEAD`指向的位置，并更新当前代码库，所以速度非常快；
- `HEAD`指向的版本就是当前版本，因此，Git允许我们在版本的历史之间穿梭，使用命令`git reset --hard commit_id`
- 穿梭前，用git log可以查看提交历史，以便确定要回退到哪个版本。
- 要重返未来，用git reflog查看命令历史，以便确定要回到未来的哪个版本
## git log
- `git log --graph --pretty=oneline --abbrev-commit`: 查看分支合并图
## 版本库
- .git目录是版本库
> ![](images/git/git1.jpeg)
## 差异比较
- `git diff HEAD --file`：比较工作区的file和版本库中file的差异
## 撤销修改
- `git checkout --file`：把工作区的file修改撤销
- `git reset HEAD --file`：把stage区的file修改撤销到工作区

## 远程仓库
### 场景1：将本地仓库关联到远程空的仓库
- `git remote add origin git@github.com:flyant007/learngit.git`：其中`origin`就是远程仓库的名字
- 把本地仓库的当前分支`master`内容推送到远程库上：`git push -u origin master`；参数`-u`把本地的`master`分支和远程的`master`分支关联起来，以后的推送或拉取时就可以简化命令为：`git push origin master`
### 场景2：从远程仓库clone
- `git clone git@github.com:flyant007/learngit.git`

## 分支
- 查看分支：`git branch`
- 创建分支：`git branch <name>`
- 切换分支：`git checkout <name>``git switch <name>`
- 创建+切换分支：`git checkout -b <name>``git switch -c <name>`
- 合并某分支到当前分支：`git merge <name>`
- 删除分支：`git branch -d <name>`

- 将本地的分支提交到远程仓库并在远程仓库创建该仓库
```
(base) baijiedeMacBook-Pro:learngit baijie$ git push --set-upstream origin dev
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 8 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 280 bytes | 280.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
remote: 
remote: Create a pull request for 'dev' on GitHub by visiting:
remote:      https://github.com/flyant007/learngit/pull/new/dev
remote: 
To github.com:flyant007/learngit.git
 * [new branch]      dev -> dev
Branch 'dev' set up to track remote branch 'dev' from 'origin'.
```

- `git clone`默认的在本地只能看到`master`分支
```
(base) baijiedeMacBook-Pro:learngit baijie$ git branch
* master
```
- 如果需要在其他分支上开发，必须要创建远程`origin`的`dev`分支到本地
```
(base) baijiedeMacBook-Pro:learngit baijie$ git switch -c dev origin/dev
Branch 'dev' set up to track remote branch 'dev' from 'origin'.
Switched to a new branch 'dev'
(base) baijiedeMacBook-Pro:learngit baijie$ git status
On branch dev
Your branch is up to date with 'origin/dev'.

nothing to commit, working tree clean
```
- 如果远程`origin`没有的仓则这么在本地创建会报错
```
(base) baijiedeMacBook-Pro:learngit baijie$ git switch -c feature origin/feature
fatal: invalid reference: origin/feature
```
- 在`dev`开发完后可以push到远程`origin`的`dev`分支：`git push origin dev
`
## rebase

参考：https://git-scm.com/book/zh/v2/Git-分支-变基

- 将提交到某一分支上的所有修改都移至另一个分支上，就像重新播放一样；一般使用rebase的目的是为了确保在向远程分支推送时能保持提交历史的整洁；无论是通过变基还是merge，整合的最终结果所指向的快照始终是一样的，只是提交的历史不同。变基是将一系列包含并行的提交按照次序应用到另一个分支上，提交历史看上去是一条串行的直线
- 假设当前的git仓的状态如下：
![分叉的提交历史](images/git/basic-rebase-1.png)
- 使用`merge`功能，会将c3和c4已经二者最近的共同祖先c2进行三方合并，生成一个新的快照并提交
![通过合并操作来整合分叉的历史](images/git/basic-rebase-2.png)
- 使用rebase
``` 
(base) baijiedeMacBook-Pro:learngit baijie$ git branch
* debug
  dev
  master
(base) baijiedeMacBook-Pro:learngit baijie$ git rebase dev
First, rewinding head to replay your work on top of it...
Fast-forwarded debug to dev.
(base) baijiedeMacBook-Pro:learngit baijie$ git log --graph --pretty=oneline --abbrev-commit
* 5c2ad76 (HEAD -> debug, origin/dev, dev) add in clone dev branch
* 19f8c8b add dev branch
* 5b0d4d6 (origin/master, origin/HEAD, master) append GPL
* 63e7a91 add distributed
* 89ccc67 write a readme file
```
![将 C4 中的修改变基到 C3 上](images/git/basic-rebase-3.png)
- 在`dev`修改完成后，切回到`master`分支，`merge`修改到`master`
```
(base) baijiedeMacBook-Pro:learngit baijie$ git switch master
Switched to branch 'master'
Your branch is up to date with 'origin/master'.
(base) baijiedeMacBook-Pro:learngit baijie$ git merge debug
Updating 5b0d4d6..5c2ad76
Fast-forward
 readme.txt | 2 ++
 1 file changed, 2 insertions(+)
(base) baijiedeMacBook-Pro:learngit baijie$ git log --graph --pretty=oneline --abbrev-commit
* 5c2ad76 (HEAD -> master, origin/dev, dev, debug) add in clone dev branch
* 19f8c8b add dev branch
* 5b0d4d6 (origin/master, origin/HEAD) append GPL
* 63e7a91 add distributed
* 89ccc67 write a readme file
(base) baijiedeMacBook-Pro:learngit baijie$ git push origin master
Total 0 (delta 0), reused 0 (delta 0)
To github.com:flyant007/learngit.git
   5b0d4d6..5c2ad76  master -> master
(base) baijiedeMacBook-Pro:learngit baijie$ git log --graph --pretty=oneline --abbrev-commit
* 5c2ad76 (HEAD -> master, origin/master, origin/dev, origin/HEAD, dev, debug) add in clone dev branch
* 19f8c8b add dev branch
* 5b0d4d6 append GPL
* 63e7a91 add distributed
* 89ccc67 write a readme file

```