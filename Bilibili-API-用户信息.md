`https://api.bilibili.com/x/web-interface/card?mid={mid}`

输入：
- mid => 用户ID，eg：1492

输出：
```javascript
{
    "code": 0,
    "message": "0",
    "ttl": 1,
    "data": {
        "card": {
            "mid": "1492", //用户ID
            "name": "Q-kun", //用户昵称
            "approve": false,
            "sex": "男",
            "rank": "10000",
            "face": "http://i0.hdslb.com/bfs/face/f92360dc5d1bac59020b48d60c827b15a26ed70e.jpg",
            "DisplayRank": "0",
            "regtime": 0,
            "spacesta": 0,
            "birthday": "",
            "place": "",
            "description": "",
            "article": 0,
            "attentions": [ //关注列表
                14164
            ],
            "fans": 406568, //粉丝
            "friend": 16,
            "attention": 16, //关注数量
            "sign": "合集点我收藏夹weibo.com/kyusuke ",
            "level_info": {
                "current_level": 6,
                "current_min": 28800,
                "current_exp": 526773,
                "next_exp": "-"
            },
            "pendant": {
                "pid": 0,
                "name": "",
                "image": "",
                "expire": 0
            },
            "nameplate": {
                "nid": 0,
                "name": "",
                "image": "",
                "image_small": "",
                "level": "",
                "condition": ""
            },
            "official_verify": {
                "type": 0,
                "desc": "bilibili直播签约主播\r\n"
            },
            "vip": {
                "vipType": 1,
                "vipDueDate": 1537113600000,
                "dueRemark": "",
                "accessStatus": 1,
                "vipStatus": 1,
                "vipStatusWarn": ""
            }
        },
        "following": true,
        "archive_count": 332,
        "article_count": 0,
        "follower": 406568
    }
}
```