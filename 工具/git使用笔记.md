# 通过vscode完成对git的管理

>以下为git常用命令以及vscode完成方式
>多人合作部分由于缺少实践,可能会出现与实际不符的理解错误,希望可以得到指正

![alt text](image-14.png)

>本图片来自B站阿婆主:技术爬爬虾讲解git的视频

![alt text](image-4.png)

---

## git克隆,提交,拉取

---

>克隆仓库将github上的的地址获取通过以下命令克隆

```bash
git clone #[ssh仓库地址]
git clone #[https仓库地址]
```

![alt text](image-2.png)

>可以直接在vscode选择克隆羡慕将复制的链接粘贴到顶部

---

>本地文件进行git管理

```bash
git init #将文件夹通过git管理起来
```

![alt text](image.png)

>可以信任文件后选择初始化仓库,就可以被git管理起来了

---

>将文件提交到暂存区以及撤销更改

```bash
git add .                #将文件提交到暂存区
git add 文件名/文件路径   #[指定文件]#将指定文件提交到暂存区
```

![alt text](image-3.png)

---

>将暂存区文件提交到本地仓库,并输入更改说明

```bash
git commit #将文件提交更改
git commit -m "[提交说明]"       #带提交说明提交
```

![alt text](image-5.png)

>可以将文件提交到本地git仓库,下方会出现提交链路

![alt text](image-6.png)

---

>将本地仓库文件推送到github远端仓库

```bash
git push #将本地仓库内容推送到远端仓库
git push -u origin main #将本地分支提交到originn仓库的main分支,将本地仓库与远端仓库建立联系,之后只需要git push就可以推送
```

![alt text](image-7.png)

---

>如果为多人合作管理项目每次修改前先拉取最新分支后再做更改

```bash
git pull #拉取远端仓库最新分支,并和本地代码合并
git pull --rebase #将远端仓库合并为单一分支
git pull = git fetch + git merge
git pull --rebase = git fetch + git rebase
```

>`git pull --rebase`拉取远端最新代码，用变基方式把本地提交移植到远端最新提交之上，不会生成 merge 合并提交记录；遇到冲突解决完后要执行 `git rebase --continue`继续变基。  
>如果提交时产生冲突可以git pull 拉取远端代码git会自动合并代码,如果遇到冲突需要手动修改冲突后再进行提交,会生成合并记录

![alt text](image-8.png)

>也可以git pull --rebase 拉取远端代码git会自动合并代码,如果遇到冲突需要手动修改冲突后再进行提交,不会产生合并记录

![alt text](image-9.png)

---

## git中的撤回操作(可以交由AI完成)

>discard[还未提交] : 放弃还没commit的文件更改  
>reset[单人使用的分支还未提交远端仓库] : 把仓库强制回退到某个历史状态,在多人协作时不要使用
>revert[多人协作的分支] : 生成反向commit抵消某次commit

---
>可以通过提交哈希id将仓库强制回退到某个历史版本,长id与短id作用相同

```bash
git reset --hard #[Commit ID]
```

![alt text](image-11.png)

>长id : b13d1a36cf38163e30edf9e471732da9beba8c19
>短id : b13d1a3

---

>分离头指针：执行 `git checkout [Commit ID]`，直接跳到某个历史提交，此时不在任何分支上。可以查看、修改代码；修改不会自动保存分支，如果需要保留修改，必须手动新建分支，否则切换其他分支后改动会丢失

```bash
git checkout #[Commit ID]
```

>执行`git checkout commitId`进入分离头指针不会自动产生新分支；在分离头指针下修改，如果想要保存改动，必须手动新建分支 `git checkout -b 新分支名`，否则切换走之后改动会丢失。

![alt text](image-10.png)

---

>可以通过反向提交来抵消某次提交

```bash
git revert #[Commit ID]
```

---

>查看两次提交修改的内容

```bash
git diff commitA commitB
```

![alt text](image-12.png)

---

>基于某次的修改创建分支,删除分支,也可以合并分支到主干分支

![alt text](image-13.png)

---

## head头指针

>hea头指针会指向main分支或其他分支的最新一次提交,只有一种例外就是detach分离头指针
---

## git工作树(可以交由ai完成)

>~~本质是将主干分支文件夹复制一份分支文件夹进行修改,可以和主干分支并行修改,修改完成后再合并为一个主干文件,可以分出多个文件,多文件并行开发提高工作效率,合并时产生合并冲突需要人工进行合并(也可以交由ai完成)  ~~
>git 分支本质是一个指向某次提交的指针。不同分支共用 git 对象库，不是复制整个项目文件夹；切换分支时 git 会更新本地工作树文件，实现多套代码版本并行开发，合并时可能出现冲突需要手动解决。

---

## 文件暂存

>文件暂存和应用存储,可以临时存储文件不用提交到暂存区,以下为具体位置

```bash
git stash        #临时储藏工作区未提交的修改
git stash pop    #恢复储藏的修改
```

![alt text](image-15.png)

---

## rebase 选择分支历史提交合并到主干分支

>如果历史分支中的提交内有不想提交的内容,可以通过Cherry Pick选择将需要合并的哈希id经行合并

```bash
git cherry-pick #[Commit ID]     #拣选指定提交合并到当前分支注意这里是横杠
```

---

## .gitignore文件

>通过创建.gitignore来设置不许要被git管理的文件,如 存放密钥的.env 文件 node_modules 第三方依赖文件等  
>文件通过文件根路径添加  
>文件夹通过文件夹根路径添加

### 注意

>`.gitignore` 只对还没有被 git 追踪的文件生效；如果文件已经 add/commit 过，再写进 gitignore 不会自动忽略，需要先删除追踪：

```bash
git rm --cached 文件名
```

![alt text](image-1.png)
