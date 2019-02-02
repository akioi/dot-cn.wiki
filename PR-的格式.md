对于每个 Commit 的 Summary ，请遵循这样的格式：

* 如果是对人物的修改请形如 `Update Source {{ name }}`
* 如果是对主题的修改请形如 `Update Theme {{ name }}`
* 如果有备注可以在后边加上 ` ({{ content }})` ，请注意那个空格以及括号是半角括号

下面是一些例子：

```plain
Update Theme Default
Update Source xxx (something...)
```
------
### 关于发布地址

在配置文件中加入`cname`标签来自定义发布域名，可以看已经传上去的两个示例。           
不写默认为`<文件名>.akioi.cn`