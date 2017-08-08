***

### loading

   * @param   {Function} 关闭后的回调方法
   * @param   {Object}   配置选项
   * @return  {String}   pop对象

```
snb.dialog.loading('Loading...');

snb.dialog.loading('Loading...', setTimeout(function () {
  snb.dialog.close()
}, 3000));
```

### alert
   * @param   {String}    弹出内容
   * @param   {Function}  关闭后的回调方法
   * @param   {Object}    配置选项
   * @return  {String}    pop对象

配置选项参数

| 名字      |     说明 |   备注   |
| :-------- | :-------:| :------- |
| content  |   要显示的内容 |  |
| callback |  关闭后的回调函数 | 有两个预设值：<br>snb.RELOAD 关闭后刷新<br>snb.BACK 关闭后返回<br>网址 关闭后跳转 |
| opts| 可选参数 | title 标题 <br>noBtn  无任何按钮（可通过返回值调用close方法关闭）<br>okText  确定按钮文字|

```
snb.dialog.alert('text');
snb.dialog.alert('text', snb.RELOAD);
snb.dialog.alert('text', function () {
  snb.dialog.loading();
});
snb.dialog.alert('text',function () {
 // do something
},{title: 'title', okText: 'OK'});
snb.dialog.alert('text',{title: 'title', okText: 'OK'});
```

### confirm
   * @param   {String}    弹出内容
   * @param   {Function}  确定后的回调方法
   * @param   {Object}    配置选项

配置选项参数

| 名字      |     说明 |   备注   |
| :-------- | :-------:| :------- |
| content  |   要显示的内容 |  |
| callback |  点击**确定**的回调函数 | 有两个预设值：<br>snb.RELOAD 关闭后刷新<br>snb.BACK 关闭后返回<br>网址 关闭后跳转 |
| opts| 可选参数 | title 标题 <br>okText  确定按钮文字|

```
snb.dialog.confirm("confirm"); // 参考alert
```

### pop
   * @param   {String}    弹出内容
   * @param   {Function}  关闭后的回调方法
   * @param   {Object}    配置选项
   * @return  {String}    pop对象

配置选项参数

| 名字      |     说明 |   备注   |
| :-------- | :-------:| :------- |
| content  |   要显示的内容 | 如果已#号开头则表示要显示页面的中隐藏的元素 |
| callback |  关闭后的回调函数 | 有两个预设值：<br>snb.RELOAD 关闭后刷新<br>snb.BACK 关闭后返回<br>网址 关闭后跳转 |
| opts| 可选参数 | width 设置宽度（默认：490px）|

`snb.dialog.pop('pop');`

### close
`snb.dialog.close();`

***

通用配置选项

| 名字      |    类型 | 默认 |   备注   |
| :-------- | :-------:| :-------:| :------- |
| layerClick | Boolean | false | 点击遮罩层关闭 |
| autoClose | Boolean | false | 根据autoCloseTime 后自动关闭弹出框 |
| autoCloseTime | Integer | | 自动关闭弹框时间（毫秒，默认3秒，设置autoClose后生效） |
| attachBg | Boolean | false | 当弹出框弹出时禁止页面滚动 |
| x | Integer | | 设置弹出框的横向坐标（绝对位置） |
| y | Integer | | 设置弹出框的纵向坐标（绝对位置） |
| offsetX | Integer | | 设置弹出框的横向坐标偏移 |
| offsetY | Integer | | 设置弹出框的纵向坐标偏移 |
| shown | Function | | 弹出框弹出后的回调方法 |


