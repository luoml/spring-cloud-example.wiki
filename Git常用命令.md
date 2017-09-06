### 日志

_一行显示分支合并历史、缩略提交校验码 (SHA-1)_
```
git log --graph --pretty=oneline --abbrev-commit
```

_显示近两次更新的内容差异_
```
git log -p -2
```

_一行显示自 2017-08-20 之后作者为 luoml 的日志记录_
```
git log --oneline --committer=luoml --since="2017-08-20"
```

### 分支

_查看所有分支_
```
git branch -a
```

_查看本地仓库分支_
```
git branch
```

_查看远程仓库分支_
```
git branch -r
```

_创建分支_
```
git branch <branchName>
```

_切换分支_
```
git checkout <branchName>
```

_创建并切换到该分支_
```
git checkout -b <branchName>
```

### 仓库迁移

_查看远程仓库 URL（假设 remote 是 origin）_
```
git remote get-url origin
```

_重新设置远程仓库 URL_
```
git remote set-url origin [new_remote_git_url]
```