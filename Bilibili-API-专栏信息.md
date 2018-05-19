https://api.bilibili.com/x/article/viewinfo?id={article_id}

输入： article_id => 视频的cv号

  输出： JSON格式如下（无中文解释者为未知）

```javascript
{
    code: 0,
    data: {
        like: 0,
        attention: false, //我是否关注
        favorite: false,  //我是否收藏
        coin: 0,  //我投币数量
        stats: {
            view: 847,
            favorite: 207, //收藏
            like: 16, //喜欢
            dislike: 0, //不喜欢
            reply: 29,//回复
            share: 1,
            coin: 2 //硬币
        },
        view: 0, // 阅读
        title: "专栏行为准则", // 标题
        banner_url: "https://i0.hdslb.com/bfs/archive/b68d74c09cc378ed0175faabe3295c14fa6b7c77.jpg@272-232-1180-701a_90p.webp",
        mid: 91221505,
        author_name: "gggwvg", // 作者
        is_author: true,
        image_urls: [
            "https://i0.hdslb.com/bfs/article/653a2847c1bdb959859edc1ff30088309e5af5de.webp"
        ],
        origin_image_urls: [ //头图
            "https://i0.hdslb.com/bfs/archive/b68d74c09cc378ed0175faabe3295c14fa6b7c77.jpg_90p.webp"
        ],
        shareable: true,
        show_later_watch: true,
        show_small_window: true,
        in_list: false
    },
    message: "0",
    ttl: 1
}
```




ps:https://api.bilibili.com/x/web-interface/article/early?jsonp=jsonp&aid=
可以用于获取专栏作者信息
https://api.bilibili.com/x/article/more?aid=
可以用于获取作者更多专栏
https://space.bilibili.com/ajax/Bangumi/getList?mid=
订阅番剧
https://space.bilibili.com/ajax/tags/getSubList?mid=
订阅标签