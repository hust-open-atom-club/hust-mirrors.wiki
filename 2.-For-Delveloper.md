## 介绍

这里是华中科技大学开源镜像站的贡献指南。竭诚为广大开发者提供部分在贡献时需要注意的东西和部分对贡献有帮助的内容。

## Varcode的使用

文档中代码块，可以使用以下变量

`${_http}` http 协议
`${_domain}` 站点域名
`${_backup_dir}`（仅限 cli 生成工具）备份文件存储路径

同时，可以参考debian，rocky文档，使用JS代码定义特殊选项（比如SUDO，版本选择）
### 实操

```cli varcode
wget ${_http}${_domain}/status.json
```
会渲染为：
```cli varcode
wget http://mirror.husts.edu.cn/status.json
```
如果开启了https，会渲染为
```cli varcode
wget http://mirror.husts.edu.cn/status.json
```

## 动态/博客（Blog）使用的必要性
在新增镜像时，必须编写blog，编写方法如下：  
在 `/blog/2025` 下创建文件，名称格式为：`月-日-change.md`