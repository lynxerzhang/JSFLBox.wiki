1.[git如何删除本地所有未提交的更改](https://www.v2ex.com/t/66718)(git clean -xdf)

2.如需列出对应文件的所有commit的hash值，可以使用git log --pretty=oneline "文件名"，随后可以使用git show "commit hash value" "filename" 来查看指定commit中的该文件的修改历史，[可以参考该篇教程](http://www.cnblogs.com/flyme/archive/2011/11/28/2265899.html)