https://api.bilibili.com/x/article/viewinfo?id={article_id}

输入： article_id => 视频的cv号

  输出： JSON格式如下（无中文解释者为未知）

"data":

{"author_name" -> 作者, 

"coin" -> 0, 

"is_author" -> False, 
 
"attention" -> False, 

"title" -> 标题, 

"show_later_watch" -> True, 

"like" -> 0, 

"favorite" -> False, 

"banner_url" -> "", 

"stats" -> {

"dislike" -> 0, 

"view" -> 阅读, 

"like" -> 喜欢, 
   
"favorite" -> 收藏, 

"share" -> 1, 

"reply" ->回复, 

"coin" -> 硬币}, 
"mid" -> 29762504, 
"image_urls" -> 封面, 

"shareable" -> True, 

"origin_image_urls" -> 头图, 

"show_small_window" -> True, 
"in_list" -> False}