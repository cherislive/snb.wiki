数据发送
***

> 使用节流方法避免双击等重复提交(1500ms)

> 当返回数据中的status为5时自动弹出alert框

   * @param   {String}   发送地址
   * @param   {Object}   配置选项，如果为字符串则当做发送参数
   * @param   {Function} 请求返回后的回调方法

***
|    名字   |    类型    | 默认 |   备注   |
| :-------- | :--------:| :---: | :------ |
| dontCheck | boolean | false | 禁用节流方法 |
| showLoad | boolean | boolean | 显示load框 |
| beforeSend | Function | | 发送前要执行的方法 |
| sendTimeout| Integer| | 设置发送延时 |
| type | String | POST | 发送类型 |
| async | boolean | true | 是否异步发送 |
| context | object | | 回调函数中的this |
| dataType | string | json | 数据类型 |
| alertPrompt | boolean | true | 当返回数据中的 ***{status}*** 为 ***{5}*** 时自动弹出alert框，并显示数据中的message或info |

> **status的字段**：**snb.config.dataFlag** （ajax请求返回数据成功与否的标示字段），在config文件中可配置

> **status的值5**：**snb.config.dataDefaultAlertVal** （ajax请求返回数据中用于定义业务异常展示的数值），在config文件中可配置

***
```
snb.sendData('http://getData/getData',
  'a=1&b=2',
  function (data) {
    console.log(data)
});

snb.sendData('http://getData/getData',
  {
    showLoad: true,
    type: 'GET',
    async: false,
    dataType: 'JSONP'
  },
  function (data) {
    console.log(data)
});
```