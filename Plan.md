## wxsg - 微信统计小帮手（wx statistic genie）

- 群里谁经常踊跃发言，大家一般都会有个直觉。但真要定性定量的出一张排行榜，一般人还做不到。
- 再者，更重要的问题是，一方面群人满为患，很多人想进进不来，而另一方面，群里却存在着很多自从进群以后就从来没有参与交流过的僵尸用户。

用**发言排行榜**鼓励积极参与者，用**沉睡鞭策榜**提醒不参与交流的用户，微信统计小帮手（wx statistic genie）能帮助群主更加有效的调动群成员的积极参与意识。

### 名词简介

每一个群成员都有以下（在统计区间内的）重要指数：

|  指数名称   | 含义           | 数据库字段名  |
| ------------- |:-------------:| -----:|
| 贡献指数 | 发言总字数累计 | word_total |
| 爱心指数 | 发言后又撤回重新修改的总字数累计 | correction_total | 
| 分享指数 | 除纯文字以外，任何其他分享的次数累计 | share_count |
| 热闹指数 | 贴表情包图的次数累计（表情包不统计在分享指数之中）| ??_count |

### Plan 

I plan to implement this once the go-wechaty project is usable. 

This is just a blue-print for now, if anyone has any more interesting idea, please chip in. Feature planned in design phase would much easier than adding them later on when design is done. 

Thanks

### Planned commands

| commands     | Explanation           |  Plan/Implemented  |
| ------------- |:-------------:| -----:|
| `sg-period` | set default reporting period from the command line.  | phase 1 | 
| `sg-top` | give 发言排行榜, the top 10 (or 20 or defined value)  of most participated users | phase 1 | 
| `sg-warn` | give 沉睡鞭策榜，the bottom 10 of least participated users, @ them when listing | phase 1 | 
| `sg-kick` | kick the person(s) given on the command line | phase 2 | 
| `sg-shovel` | kick bottom 10 of least participated users, @ them before kicking | phase 2 | 

### Syntax

#### `sg-period days-top [days-warn]`

E.g., 

- `sg-period 7 30` means to give statistics of active users for the past week, and least active users for the past 30 days.

On second thought, I might not need this. 

#### `sg-top [number [period]]`

E.g., 

- `sg-top`, or `sg-top 10` will give top 10 active users for the past week.
- `sg-top 20 10` will give top 20 active user for the past 10 days.

#### `sg-warn [number [period]]`

E.g., 

- `sg-warn` or `sg-warn 10`, will warn the least 10 active users of the past 30 days.


#### `sg-kick reason person [person...]`

- kick the person(s) given on the command line.
- explain the reason and @ them before kicking.

E.g., `sg-kick "group rule violation" @him @her ...`

### Question(s)

- I remember it was difficult to get the "group alias" (named used within this group) from weixin API. That will affect the listing of all the lists, as not using the group alias might confuse some people. I don't know what's the situation now. 

### Design considerations

-  The "贡献指数" is named _"word"_ total in DB, instead of _"char"_ total, is manly for clarification purpose:
   * Each Chinese character will be counted as 1, yet
   * Each English word will be counted as 1, if they show up in the message


### Platform/Status

- Was initially considered for [wechaty/go-wechaty](https://github.com/wechaty/go-wechaty/issues/21) (***payware***)
- But it's been over a year now (since [my issue](https://github.com/wechaty/go-wechaty/issues/21) was logged), and `go-wechaty` is still far from ready to use
- So I'm currently targeting [`openwechat`](https://github.com/eatMoreApple/openwechat/) instead (***freeware***)
- For the [Implemented DB](https://github.com/suntong/wxsg/tree/master/xoWxstat), here are its
  * [data structure ER-Diagram (ver 1.00)](https://gist.githubusercontent.com/suntong/3ca1c222350abd6042994273e97e629e/raw/bf556782e549776950a03721f642bd957b14c27b/QuickDBD-export.svg)
  * [data schema.sql](https://github.com/suntong/wxsg/blob/master/def_wxstat/db_schema.sql)