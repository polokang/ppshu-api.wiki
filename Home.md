## 商铺信息管理
1. 根据会员信息获取商铺列表

2. 根据商铺busi_id 修改商铺信息


## 分类设置

1. 根据parent ID 获取分类信息

`[Get] /weapp/nav/find/where?father_id=0`   

response   

```json
{
    "code": 200,
    "data": [
        {
            "id": 1,
            "category": "交易平台",
            "father_id": 0,
            "a_id": 1,
            "icon_address": "http://pps-sydney.oss-ap-southeast-2.aliyuncs.com/uploads/1578380567412-FB_IMG_1544482166254.jpg",
            "createdAt": "2019-09-14T15:01:08.000Z",
            "updatedAt": "2020-01-07T07:02:48.000Z"
        },{...}
    ]
}
```
