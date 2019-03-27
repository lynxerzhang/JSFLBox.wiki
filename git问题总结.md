1.[git如何删除本地所有未提交的更改](https://www.v2ex.com/t/66718)(git clean -xdf)

2.如需列出对应文件的所有commit的hash值，可以使用git log --pretty=oneline "文件名"，随后可以使用git show "commit hash value" "filename" 来查看指定commit中的该文件的修改历史，[可以参考该篇教程](http://www.cnblogs.com/flyme/archive/2011/11/28/2265899.html)

3.追踪代码问题常用git blame这个命令, git blame -L 620,620 test.js 加上参数L用来查看第620行的代码，git blame -L 620,+10 test.js表示从620行开始查阅如下10行的代码，这样可以避免多行数的js查阅起来不方便的问题, 同时由于git blame只能查看最近一次修改的历史记录，对于查看之前的修改历史不甚方便，所以可以使用git log这个命令，git log -L 620,620:test.js, 注意在行数后面使用了冒号，该命令可以自动调出该js对于该行修改的所有commit，方便我们追踪。

4.线性排查问题总结, git log --decorate -20, git checkout HEAD~1 找到对应问题的commit id, git show '此处为commit的唯一标识符', 有些commit是合并提交的，所以可以使用git diff 进行排查 git diff '此处为commit的唯一标识符1' '此处为commit的唯一标识符2' --stat, 同时查看某个文件在2个commit之间的差异也可以使用git diff, git diff '此处为commit的唯一标识符1' '此处为commit的唯一标识符2' '此处为文件路径'