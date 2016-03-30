Welcome to the weipan wiki!
#微盘第三方开发

* 微盘有开放的api，参考 [微盘开发者文档](http://vdisk.weibo.com/developers/index.php?module=api&action=apiinfo)
* 以下为linux系统中，qt作为开发工具下的第三方开发，积累了前人及网上的一些资源。

-------------------

## 1、授权
<p>需要使用微盘的 OAuth2 认证

- **URL**: https://auth.sina.com.cn/oauth2/authorize?
- **Method**: GET
- **Arguments**:
 * client_id     必需；在注册开发者时的id，唯一
 * redirect_uri  必需；回调地址，https://api.weibo.com/oauth2/default.html
 * response_type 必需；这个应用中用的token
 * display       非必需；客户端开发设置为mobile，使得窗口可以稍微合理一些