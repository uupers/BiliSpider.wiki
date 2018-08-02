---

**本教程是写给不懂数据库的小白看的，大神们也可以提出意见，或者直接修改 Wiki 的内容。**

---

# Navicat 的安装、配置和使用

作为一个小白，命令行工具肯定比不上图形用户界面。所以我们这里主要介绍图形界面软件的安装、配置和使用。

如果你在此前已经在官网上下载了 MySQL 的社区版，那么已经自带了一个 MySQL Workbench，嗯，折腾了一小时之后你会发现它对新手很不友好，而且语言还是英文的。

这时，你可以选择 [Navicat](https://www.navicat.com/en/)。不过 Navicat 是收费的，这可咋整？

当然是支持正版啦！（这里偷偷附上一个链接：[Navicat Premium 12.0.24安装与激活](https://blog.csdn.net/rcnjtech/article/details/79160433)，按照步骤来，亲测有效。啊，偷偷用就好啦，我可啥都没说啊。）

安装好后打开 Navicat，可以看到界面是这样的：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43575779-3d81c260-967a-11e8-940d-747aa15198f8.png">
</p>

当然，你的界面里面肯定没有 `bili-view` 和 `localhost_3306` 这两项，这是我之前已经添加好的数据库连接。

数据库就是存放数据的仓库，但是我们一般不想把整个数据库下载下来，而是远程访问和操作，只导出我们感兴趣的部分。

所以组织爬取的数据是存储在远程服务器上的，供大家使用。下面我们就来讲怎么连接远程数据库。

# 建立新的数据库连接

点击 **连接** -> **MySQL**：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43576434-f1d51446-967b-11e8-954a-55671588e15e.png">
</p>

弹出如下界面：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43576659-6f9882be-967c-11e8-88c2-61463d6e23d9.png">
</p>

填写必要的信息：（这个可以来问爬虫组的小伙伴哦）

* 连接名：这个你随便填什么都可以。
* 主机：`xxx.xxx.com`
* 端口：`xxxxx`（一串数字）
* 用户名：`xxxx`
* 密码：`xxxxxx`

点击确定，就会发现左侧栏里出现了一个新的连接，显示的文字就是你之前定义的连接名。

选择该连接，**右键** -> **打开连接**，这时你会发现它绿了。双击后展开，像这样：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43577111-89389032-967d-11e8-97e9-4a675b3702bc.png">
</p>

你还可以再展开**表**，因为我们的数据都是以表的形式存储在数据库里的。

# 查询和导出数据

选择一个你感兴趣的表，**右键** -> **打开表**，比如：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43577350-2f98c88e-967e-11e8-8b48-d34cc9f5f758.png">
</p>

这里的数据默认只显示前 1000 条。

你可以按照不同的字段对数据排序，就像操作 Excel 一样。

如果你想导出某个表，然后到本地处理，可以在左侧栏，选中该表，**右键** -> **导出向导**，弹出如下对话框：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43577652-03241fb4-967f-11e8-9619-1d2dfdd2f2bc.png">
</p>

一般我们选择 CSV 格式，当然你也可以选择其他的文件类型。

选择要导出的表和保存路径：

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/43577815-7de90c6e-967f-11e8-9b5c-fe82c8377038.png">
</p>





如果需要接下来就需要具备一点