获取cookie和设置cookie
***
  * @param   {String}  名字
  * @param   {String}  值
  * @param   {Object}  配置选项
  * @return  {String}  当只有名字时返回名字对应值

| Key | 类型 | 默认  | 备注 |
| :-------- | --: | ------:| :--: |
| expires | String |    | 有限日期 可以是一个整数或一个日期
| path | String  |  | cookie值保存路径，默认与创建页路径一致
| domain| String | | cookie所在的域
| secure|boolean | | true时，创建的Cookie会被以安全的形式向服务器传输，也就是只能在 HTTPS 连接中被浏览器传递到服务器端进行会话验证



```
snb.cookie('aa',1); // 设置cookie值aa为1
snb.cookie('aa'); // 获得cookie aa值
snb.cookie('aa',1,{expires:1}); // 设置cookie值aa为1并且有效期为1天
snb.cookie('aa', 1, {expires: new Date(Date.parse(new Date()) + 1000 * 60 * 60 * 4)}); // 2小时
snb.removeCookie('aa');
```