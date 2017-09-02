# log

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