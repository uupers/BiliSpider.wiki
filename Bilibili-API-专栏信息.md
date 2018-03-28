https://api.bilibili.com/x/article/viewinfo?id={article_id}

输入： article_id => 视频的cv号

  输出： JSON格式如下

"data":

      data":{

"like":0,

"attention":未知,

"favorite":未知,

"coin":未知,"

stats":{

"view":阅读量,

"favorite":收藏数,

"like":喜欢数,

"dislike":未知,

"reply":回复,

"share":分享,

"coin":收到硬币数,

"title":标题,

"banner_url":未知,

"mid":未知,

"author_name":作者id,

"is_author":true/false，未知,

"image_urls":头图,

"origin_image_urls":原图（大概）,

"shareable":未知,

"show_later_watch":未知,

"show_small_window":未知,

"in_list":未知},

"message":未知,

"ttl":未知}