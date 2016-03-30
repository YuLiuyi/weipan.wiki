#微盘第三方开发

* 微盘有开放的api，参考 [微盘开发者文档](http://vdisk.weibo.com/developers/index.php?module=api&action=apiinfo)
* 以下为linux系统中，qt作为开发工具下的第三方开发，积累了前人及网上的一些资源。

-------------------

## 1、授权
>需要使用微盘的 OAuth2 认证

- **URL**: https://auth.sina.com.cn/oauth2/authorize?
- **Method**: GET
- **Arguments**:
 * `client_id`     `必需`；`在注册开发者时的id，唯一`
 * `redirect_uri`  `必需`；`回调地址，https://api.weibo.com/oauth2/default.html`
 * `response_type` `必需`；`这个应用中用的token`
 * `display`       `非必需`；`客户端开发设置为mobile，使得窗口可以稍微合理一些`
 
 ####授权成功
>首先会弹出微盘官方提供的登录页面，登录成功后会得到重要参数并且跳到回调页面
- **Arguments**:
 * `access_token`=d2293d6663idYve3pWCk42RJDNI3d257
 * `expires_in`=1459325593
 * `time_left`=84921
 * `uid`=3017703384
- **Response**:`(application/json)`
 
 ####授权失败
>请查阅 [错误代码说明](http://vdisk.weibo.com/developers/index.php?module=api&action=errorcode)

>授权完成之后，将获取到的token、uid保存起来，token在之后所有的请求中都必须带上这个参数，注意请求过期时间间隔expires_in


--------------------
##2、获取用户信息
- **URL**: https://api.weipan.cn/2/account/info?
- **Method**: GET
- **Arguments**:
 * `access_token`     `必需`；
- **Response**:`(application/json)`

 ####获取成功
``` json
{
    "uid":"94401486",
    "sina_uid":"3017703384",
    "quota_info":
            {"quota":"3221225472",
            "consumed":"9480212"},
    "verified":false,
    "screen_name":"\u96be\u9053\u865a",
    "user_name":"\u96be\u9053\u865a",
    "location":"\u5929",
    "profile_image_url":"http:\/\/tp1.sinaimg.cn",
    "avatar_large":"http:\/\/tp1.sinaimg.cn",
    "gender":"f",
    "member_status":0
}
.
```
 解析json数据，获得所需要的元素。

 ####获取失败
>请查阅 [错误代码说明](http://vdisk.weibo.com/developers/index.php?module=api&action=errorcode)

--------------------
##3、新建文件夹
- **URL**: https://api.weipan.cn/2/fileops/create_folder?access_token=&root=sandbox&path=
- **Method**: POST
- **Arguments**:
 * `access_token`     `必需`；
 >以下两个参数都是以post方式提交
 * `root`     `必需` `都为sandbox`；
 * `path`     `必需` `新建文件夹的路径`；

- **Header**: Content-Type: application/x-www-form-urlencoded
- **Response**:`(application/json)`

 ####新建成功
``` json
{
    "size": "0 bytes",
    "hash": "eb78a93f30b7c902c20be2cadc1c5d11",
    "rev": "8d4f9d0d",
    "thumb_exists": false,
    "bytes": "0",
    "modified": "Wed, 26 Dec 2012 11:49:39 +0000",
    "path": "/test",
    "is_dir": true,
    "root": "basic",
    "icon": "folder",
    "revision": "115626001",
    "is_deleted": false
}
.
```
 解析json数据，获得所需要的元素。

 ####获取失败
>请查阅 [错误代码说明](http://vdisk.weibo.com/developers/index.php?module=api&action=errorcode)


