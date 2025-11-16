文档中代码块，可以使用以下变量
${_http} http 协议
${_domain} 站点域名
${_backup_dir}（仅限 cli 生成工具）备份文件存储路径
同时，可以使用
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