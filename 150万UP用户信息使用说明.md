## 简介
这份150万的UP用户信息是截止于2018-03-10爬取的内容，相关数据存储在公共mongodb中。

## 获取方式
可使用任意mongo客户端（比如 [mongodb compass](https://www.mongodb.com/download-center#compass)，[Robo 3T](https://robomongo.org)），通过下面的地址进行访问
```
mongodb://spiderrd:spiderrd@45.32.68.44:37017/up_info
```
**2018-04-28更新：该Mongo数据源已经不再维护**

如何使用 GUI 工具查看数据库信息？请见 [这一小节](https://github.com/uupers/BiliSpider/wiki/150%E4%B8%87UP%E7%94%A8%E6%88%B7%E4%BF%A1%E6%81%AF%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E#%E7%94%A8%E6%88%B7%E7%95%8C%E9%9D%A2%E5%B7%A5%E5%85%B7%E4%BD%BF%E7%94%A8%E8%AF%B4%E6%98%8E%E4%BB%A5-robo-3t-%E4%B8%BA%E4%BE%8B%E5%85%B6%E4%BB%96%E8%BD%AF%E4%BB%B6%E7%B1%BB%E4%BC%BC)。

## 数据结构说明
```javascript
{
    "_id": "5a9eb839f4ba2f215cd69e12", //mongodb自动生成的主键
    "mid": "123",//UP的用户ID
    "archive_count": 2,//上传过的稿件数量
    "attentions": "21331646,8522810,4167742,3013672",//关注的用户
    "exp": 6387,//经验值，可根据公式换算成等级
    "face": "34c5b30a990c7ce4a809626d8153fa7895ec7b63.gif",//头像，使用时需要加上"http://i2.hdslb.com/bfs/face/"前缀
    "fans": 16866,//粉丝数
    "friend": 0,//好友数
    "name": "bishi",//用户名
    "sex": 0,//性别 0-男,1-女,2-保密
    "sign": ""//个性签名
}
```

ps : 使用python远程访问请参考[connect_to_remote_mongodb_demo.ipynb](https://github.com/uupers/BiliSpider/blob/master/connect_to_remote_mongodb_demo.ipynb)

---

## 用户界面工具使用说明（以 Robo 3T 为例，其他软件类似）
* 首先到 [Robo 3T 官网](https://robomongo.org/) 下载 Studio 3T 或者 Robo 3T，我这里用的是后者。
* 安装完成后，打开 Robo 3T 界面
* 选择 `File` > `Connect` ，弹出对话框 **MongoDB Connections**
* 点击 `create`，新建一个连接

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/37696012-68783880-2d0e-11e8-89a9-66341db0acb7.png">
</p>


* 设置连接选项，包含两个方面，分别是：**Connection** 和 **Authentication**
* **Connection** 的设置
  * Type: `Direct Connection`（默认）
  * Name: 随便取，比如 `bili-spider`
  * Address: 这一行有两个输入框，前一个输入框只输入服务器地址，后一个输入框只输入端口
    * IP：`45.32.68.44`
    * 端口：`37017`

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/37696010-680e44fc-2d0e-11e8-937b-01300bf18820.png">
</p>

* **Authentication** 的设置
  * 首先勾选 `Perform authentication`
  * Database: `bilibili_spider`
  * User Name: `spiderrd`
  * Password: `spiderrd`
  * Auth Mechanism: `SCRAM-SHA-1`（默认）

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/37696011-68432abe-2d0e-11e8-935c-94907b698706.png">
</p>

* 点击 `Save` 完成设置，回到 **MongoDB Connections** 页面，可以看到有一个已经设置好的连接选项
* 选择该连接，点击下方的 `Connect`

<p align="center">
<img src="https://user-images.githubusercontent.com/15179365/37696122-41f97fa6-2d0f-11e8-974b-282dda295361.png">
</p>

* 大功告成！剩下来的操作各位就可以自己慢慢摸索啦！
