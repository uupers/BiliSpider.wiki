`https://api.bilibili.com/x/player/pagelist?aid={aid}`

### 输入：
- aid => 视频ID，eg：21907297

### 输出：
```
{
    code: 0,
    message: "0",
    ttl: 1,
    data: [{
        cid: 36172424,  // 每一P的ID
        page: 1,        // 每一P的索引，从1开始
        from: "vupload",
        part: "",       // 每一P的名字
        duration: 239,  // 时长（秒）
        vid: "",
        weblink: ""
    }]
}
```