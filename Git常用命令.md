##Git 命令

1. git clone 复制的地址
2. git log     //查看git提交记录
3. git log -p //查看每个commit的改动细节
4. git log --stat //查看简要统计
5. git show //查看当前commit的改动内容，加commit码，可以查看任意一个commit的改动内容
6. git diff --staged // 显示暂存区和上一条提交之间的不同
7. git diff // 显示工作目录与暂存区的不同
8. git diff HEAD // 显示工作目录与上一条提交的不同
9. git status  //查看当前状态
10. git add // 添加文件，”git add . “ 代表添加所有未添加的文件
11. git commit
12. git commit --amend //追加到上一个commit，最好是本地commit，远程commit会多一个提交
13. git push
14. git pull  // fetch -> merge
15. git branch branch_name // 创建分支，但并未切换到新创建的分支
16. git checkout branch_name // 切换分支
17. git checkout -b branch_name. // 创建分支，并切换到新分支
18. git branch -d branch_name // 删除分支，但是当分支branch_name没有被合并到master分支，就会删除失败
19. git branch -D branch_name   //  强制删除分支
20. git branch // 查看本地所有分支
21. git branch -a // 查看本地及远程所有分支
22. git push origin -d branch_name // 删除远程仓库的分支
23. git push origin branch_name  // 将新建的分支推到远端仓库（origin 代表远端仓库）
24. git push --set-upstream origin branch_name // 猜测：本地branch_name没有跟远程branch_name关联，所以需要此命令将其关联起来
25. git reset HEAD //取消所有文件暂存
26. git reset HEAD file_name // 取消特定文件暂存
27. git reset —soft commit_id // 撤销已提交的commit，不会修改暂存区和工作区
28. git reset —mixed commit_id //撤销已提交的commit和暂存区，不会修改工作区
29. git reset —hard commit_id // 彻底将工作区、暂存区和已提交的commit恢复到指定的commit_id
30. git checkout .  //舍弃工作目录下的所有修改
31. git merge branch_name// 将分支branch_name合并到当前分支，并生成一个新的commit，如果合并有冲突，手动解完，再次add -> commit就可以了
32. git merge --abort // 取消合并
33. git rebase branch_name  // 已branch_name作为基础点 
34. git rebase -i //交互式rebase


**备注：**

1. untracked files   // 未追踪的文件，可以通过git add 来添加
2. not staged for commit  // staged 已暂存，可以通过git add 来添加
3. merge 空操作：合并的分支落后于当前分支，并没有分叉
4. merge fast-forward: 合并的分支领先于当前分支，并没有分叉
5. 暂存区：准备要commit的内容
6. 工作目录：还没有添加到暂存区的内容，可以通过git add添加
7. 如果一个文件从来没有被git add, 那通过diff是看不到此文件的，因为此文件不被git识别
8. git reset 只撤销本地commit，如果是远程commit，则相当于checkout的作用