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
git add #将文件提交到暂存区
git add #[指定文件]#将指定文件提交到暂存区
```

![alt text](image-3.png)

---

>将暂存区文件提交到本地仓库,并输入更改说明

```bash
git commit #将文件提交更改
gitt committ -m "[提交说明]" #带提交说明提交
```

![alt text](image-5.png)

>可以将文件提交到本地git仓库,下方会出现提交链路

![alt text](image-6.png)

---

>将本地仓库文件推送到github远端仓库

```bash
git push #将本地仓库内容推送到远端仓库
git push -u originn main #将本地分支提交到originn仓库的main分支,将本地仓库与远端仓库建立联系,之后只需要git push就可以推送
```

![alt text](image-7.png)

---

>如果为多人合作管理项目每次修改前先拉取最新分支后再做更改

```bash
git pull #拉取远端仓库最新分支,并和本地代码合并
git pull --rebase #将远端仓库合并为单一分支
```

>如果提交时产生冲突可以git pull 拉取远端代码git会自动合并代码,如果遇到冲突需要手动修改冲突后再进行提交,会生成合并记录

![alt text](image-8.png)

>也可以git pull --rebase 拉取远端代码git会自动合并代码,如果遇到冲突需要手动修改冲突后再进行提交,不会产生合并记录

![alt text](image-9.png)

---

## git中的撤回操作(可以交由AI完成)

>discard[还未提交] : 放弃还没commit的文件更改  
>reset[单人使用的分支还未提交远端仓库] : 把仓库强制回退到某个历史状态  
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

>分离头指针,回退到某个历史分支,产生一个新的分支,可以在这里查看历史代码,也可以在历史分支上进行修改但是不推荐

```bash
git detach #[Commit ID]
```

![alt text](image-10.png)

---

>可以通过反向提交来抵消某次提交

```bash
git revert #[Commit ID]
```

---

>查看两次提交修改的内容

```bash
git diff #[Commit ID]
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

>本质是将主干分支文件夹复制一份分支文件夹进行修改,可以和主干分支并行修改,修改完成后再合并为一个主干文件,可以分出多个文件,多文件并行开发提高工作效率,合并时产生合并冲突需要人工进行合并(也可以交由ai完成)

---

## 文件暂存

>文件暂存和应用存储,可以临时存储文件不用提交到暂存区,以下为具体位置

![alt text](image-15.png)

---

## rebase 选择分支历史提交合并到主干分支

>如果历史分支中的提交内有不想提交的内容,可以通过Cherry Pick选择将需要合并的哈希id经行合并

```bash
git Cherry Pick #[Commit ID]
```

---

## .gitignore文件

>通过创建.gitignore来设置不许要被git管理的文件,如 存放密钥的.env 文件 node_modules 第三方依赖文件等  
>文件通过文件根路径添加  
>文件夹通过文件夹根路径添加

![alt text](image-1.png)
