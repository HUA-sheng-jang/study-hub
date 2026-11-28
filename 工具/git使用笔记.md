# 通过vscode完成对git的管理

>以下为git常用命令以及vscode完成方式

![alt text](image-4.png)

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
```

![alt text](image-3.png)

---

>将暂存区文件提交到本地仓库,并输入更改说明

```bash
git commit #将文件提交更改
```

![alt text](image-5.png)

>可以将文件提交到本地git仓库,下方会出现提交链路

![alt text](image-6.png)

---

>将本地仓库文件推送到github远端仓库

---

>通过创建.gitignore来设置不许要被git管理的文件,如 存放密钥的.env 文件 node_modules 第三方依赖文件等  
>文件通过文件根路径添加  
>文件夹通过文件夹根路径添加

![alt text](image-1.png)
