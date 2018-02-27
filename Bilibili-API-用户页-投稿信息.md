`http://space.bilibili.com/ajax/member/getSubmitVideos?mid={mid}&pagesize={page_size}&page={page_number}`

      输入：
      * mid => up主id
      * page_size => 单页显示条目数（上限 100）
      * page_number => 页码

      输出：JSON格式如下
```json
      "data":
      {
            "tlist":
            {
                  "number(分区编号)":
                  {
                        "tid": "与number相等",
                        "count": "该分区下投稿数量",
                        "name": "分区名称"
                  }
            },
            "vlist":
            [
                  {
                        "comment": "评论数",
                        "typeid": "分区类型",
                        "play": "播放数",
                        "pic": "封面地址",
                        "subtitle": "子标题",
                        "description":"视频描述",
                        "copyright": "1表示原创 2表示搬运",
                        "title": "标题",
                        "review": "未知",
                        "author": "作者",
                        "mid": "作者id",
                        "created": "投稿时间（时间戳）",
                        "length": "视频时长",
                        "video_review": "弹幕数",
                        "favorites": "收藏数",
                        "aid": "视频id",
                        "hide_click": "隐藏播放量显示？"
                   }
            ],
            "count": "总视频投稿数",
            "pages": "总显示页数"
       }
```